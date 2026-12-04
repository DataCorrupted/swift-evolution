# Direct dispatch for members of ObjC-exposed classes

* Proposal: [SE-NNNN](nnnn-objc-direct.md)
* Authors: [Peter Rong](https://github.com/DataCorrupted), [Sharon Xu](https://github.com/sharonxu)
* Review Manager: TBD
* Status: **Awaiting review**
* Implementation: [swiftlang/swift#91894](https://github.com/swiftlang/swift/pull/91894)
* Experimental Feature Flag: `ObjCDirect`
* Review: ([first pitch](https://forums.swift.org/t/pitch-introduce-objc-direct-attribute/65138)) ([second pitch](https://forums.swift.org/t/pitch-2-objcdirect-direct-dispatch-for-objective-c-exposed-methods/89708))

## Summary of changes

`@objcDirect` lets ObjC call a method, initializer, property or subscript of an ObjC-exposed class directly, as a C function, with no selector or runtime metadata. Nothing can override a direct member or find it at run time. `@objc @implementation` can now implement a header's `objc_direct` members.

## Motivation

In Swift, `@objc` always gives a member a method-list or property-list entry, a selector, and dynamic dispatch through `objc_msgSend` at each ObjC call site. **Swift has no good way to let ObjC code call a member with static dispatch.**

But ObjC developers can select direct dispatch with Clang 10 (2020) and later. With `__attribute__((objc_direct))` or `@property (direct)`, Clang emits no runtime metadata for the member and changes each call into a C function call. Because of this difference, Swift interoperability is not complete, Swift is less easy to use, and binaries contain metadata that no lookup uses.

### Complete interoperability

**Today, Swift cannot define a direct method or diagnose an incorrect use of one.** Swift can call an `objc_direct` method declared in a header. But each ObjC call to a Swift method uses dynamic dispatch, because Swift never emits a direct method. The "Future directions" of [SE-0436][se0436-future] list `objc_direct` methods and `direct` properties as members that `@objc @implementation` cannot implement. As a result, Swift cannot implement a class whose header declares these members.

Also, **code with an incorrect use of a direct method compiles and fails only at run time.** For example, without this proposal, an imported `objc_direct` method can witness a required `@objc` protocol requirement. The conformance compiles. But each call through the protocol fails with an unrecognized selector, or, with no error, runs a superclass method that has the same selector. With the `ObjCDirect` feature, the compiler diagnoses most incorrect uses at build time. *Detailed design* lists the rejected uses. *Appendix: violations that the compilers cannot diagnose* lists common cases.

### Ease of use

**A `direct` ObjC method that moves to a Swift class loses direct dispatch, with no warning.** The Swift version adds the metadata that the ObjC version avoided. A rewrite that operates in the same way makes the binary larger, and the developer cannot easily prevent the increase. An `@objc @implementation` of the class with the same header also does not help.

**The other way is a hand-written thunk.** A developer can get a direct call from ObjC into Swift only through a free function. `@c` or `@objc` ([SE-0495][se0495]) exposes this function with a C entry point. But the function is outside the method's class, needs more maintenance, and does not get the bridging that an `@objc` thunk gives automatically.

### Optimization

`@objc` sets exposure and dispatch together. As a result, a member that only ObjC code in the same image calls still has runtime metadata that no lookup uses. An *image* is an executable, a dynamic library or a loadable bundle. **A direct member has no method-list or property-list entry, no method type encoding, and no selector reference.** If no code calls a direct member with a hidden entry point, an optimized build linked with `-dead_strip` removes this entry point. The method-list entry of an `@objc` member that is not direct keeps that member in the image. The size decrease is largest for direct members that are not `public` (*Implications on adoption*).

## Background: the direct-method ABI

Clang's `objc_direct` attribute (Clang 10, 2020) changes a method call into a C call to the implementation, with no selector and no runtime metadata. To keep the semantics of a message send, some code must return zero for a `nil` receiver. Before a class method runs, some code must make sure that the runtime prepared (*realized*) the class. In the default ABI, the callee does both, and its symbol `\01-[Class sel]` is always hidden. Clang 23 adds a second ABI, which only `-fobjc-direct-precondition-thunk` enables ([LLVM RFC][llvm-rfc], [#170616][pr16], [#170618][pr18]). In this ABI, each caller does both in a small *precondition thunk* that Clang emits. The implementation gets the symbol `-[Class sel]D`, whose visibility the declaration controls.

| | Default ABI | Precondition-thunk ABI (Clang 23, with the flag) |
|---|---|---|
| Symbol | `\01-[Class sel]`, always hidden | `-[Class sel]D`, hidden if the declaration has no visibility attribute |
| `nil` check | in the callee, always | in the caller's `-[Class sel]D_thunk`, only where the receiver can be `nil` |
| Class realization | in the callee, always | in the same thunk |

With the precondition-thunk ABI, Swift needs to emit only the implementation. The default ABI hides each direct symbol, so a library cannot export a direct member. In the default ABI, each Swift implementation must do the `nil` check, and a class method must also make sure that its class is realized.

[llvm-rfc]: https://discourse.llvm.org/t/rfc-optimizing-code-size-of-objc-direct-by-exposing-function-symbols-and-moving-nil-checks-to-thunks/88866
[pr16]: https://github.com/llvm/llvm-project/pull/170616

## Proposed solution

`@objcDirect` is a new attribute for a method, initializer, property or subscript of a class exposed to ObjC:

```swift
@objc public final class Cache: NSObject {
  @objcDirect var capacity: Int

  @objcDirect init(capacity: Int) { … }

  @objcDirect subscript(index: Int) -> NSObject? { … }

  @objcDirect func lookup(_ key: String) -> NSObject? { … }
  @objc       func refresh() { … }
}
```

`@objcDirect` follows these rules ([*Semantics*](#semantics)):

1. **`@objcDirect` includes `@objc`.** On a member that is not exposed, `@objcDirect` adds the exposure, and the compiler does the normal `@objc` checks.
2. **`@objcDirect` gives static dispatch.** The compilers (Swift and Clang) bind each call, from Swift or ObjC, to the member's one implementation at compile time, and not at run time:
   - **(2a) No override.** An override runs only through dynamic dispatch, but a direct member has no vtable or method-list entry. As a result, no subclass member can override a direct member in any module, and a direct member cannot override another member.
   - **(2b) No runtime lookup.** No use through the ObjC runtime can find a direct member, because the member has no selector reference, method-list entry or property-list entry. These uses include `#selector`, `#keyPath`, key-value coding and observing, `AnyObject` lookup, a witness of an `@objc` protocol requirement, `perform(_:)`, `respondsToSelector:`, swizzling and runtime introspection. The compiler diagnoses the uses that it can find (*Uses that need the ObjC runtime (2b)* in *Semantics*). These diagnostics are errors for a member declared in Swift, or implemented in Swift in the same module. For a member declared `objc_direct` in ObjC and not implemented in Swift in the same module, most diagnostics are warnings until the next language mode. The other uses fail at run time, or operate as if the member is not there, with no error.
   - **(2c) No forwarding.** A direct call runs the member's implementation on any receiver. As a result, a call on a receiver of the wrong class, such as a proxy, is undefined behavior.

The generated header declares each direct member with Clang's `objc_direct` attribute, through the macros `SWIFT_OBJC_DIRECT` and `SWIFT_OBJC_DIRECT_PROPERTY`:

```objc
@interface Cache : NSObject
@property (nonatomic, SWIFT_OBJC_DIRECT_PROPERTY) NSInteger capacity;

- (nonnull instancetype)initWithCapacity:(NSInteger)capacity OBJC_DESIGNATED_INITIALIZER SWIFT_OBJC_DIRECT;

- (NSObject * _Nullable)objectAtIndexedSubscript:(NSInteger)index SWIFT_WARN_UNUSED_RESULT SWIFT_OBJC_DIRECT;

- (NSObject * _Nullable)lookup:(NSString * _Nonnull)key SWIFT_WARN_UNUSED_RESULT SWIFT_OBJC_DIRECT;
- (void)refresh;
- (nonnull instancetype)init SWIFT_UNAVAILABLE;
+ (nonnull instancetype)new SWIFT_UNAVAILABLE_MSG("-init is unavailable");
@end
```

A direct member has two entry points. Swift code calls the *native entry point*, as for any `final` member. ObjC code calls the *direct entry point*, which is the `@objc` thunk under the symbol `-[Class sel]D`.

ObjC calls compile to static calls. The Swift module defines one symbol per direct entry point, and no direct entry point takes `_cmd` ([*Code generation*](#code-generation)):

```llvm
define hidden i64  @"-[Cache capacity]D"(ptr %0)
define hidden void @"-[Cache setCapacity:]D"(ptr %0, i64 %1)

define hidden ptr  @"-[Cache initWithCapacity:]D"(ptr %0, i64 %1)

define hidden ptr  @"-[Cache objectAtIndexedSubscript:]D"(ptr %0, i64 %1)

define hidden ptr  @"-[Cache lookup:]D"(ptr %0, ptr %1)
```

ObjC source does not change. `[cache lookup:key]` compiles to a direct call, but `[cache refresh]` stays a message send. In this proposal, a *plain* member or accessor, such as `refresh`, is exposed to ObjC, but is not direct.

Each direct entry point has its own symbol. The compiler exports this symbol only for a `public` member of a `public` or `open` class, or for an `internal` or `package` member under `-enable-testing`. Because `Cache`'s direct members are `internal`, their symbols are hidden, and code in another image cannot link against them. We designed `@objcDirect` for an `internal` direct member that ObjC code in the same image calls. An app's generated header declares these members by default, but a library's ObjC code needs a header that includes `internal` declarations (*Linking and visibility*). A direct symbol is not qualified by its module, so classes with direct members need unique ObjC names.

To call a direct member, ObjC code must use `-fobjc-direct-precondition-thunk`. A Swift caller of a direct method declared in ObjC must use the flag if the code that defines the method uses it. If that code does not use the flag, the caller must not use it. This rule applies with or without the feature ([*Linking and visibility*](#linking-and-visibility)).

## Detailed design

### Semantics

This section explains the rules (1), (2a), (2b) and (2c) of *Proposed solution* with more detail.

#### Exposure to ObjC (1)

**`@objcDirect` exposes the member to ObjC, and the compiler does the normal `@objc` checks.** This section is about direct members that the generated header prints. *`@objc @implementation`* is about members that an ObjC header declares and `@objc @implementation` implements.

**A direct member can be a method (instance or class method), initializer, property or subscript, in a class or an extension of it.** The class must be exposed to ObjC and declared at file scope or in ObjC. The compiler rejects `@objcDirect` on:

* global functions, and members of a struct, enum or protocol
* members of a class that is not exposed to ObjC, for example a generic class, a class with a generic ancestor, or a Swift class with no ObjC ancestor
* members of a local class, which no header prints
* members of a nested class declared in Swift. This proposal does not include them now, because a nested class gives ObjC callers no advantage (*Future directions*).
* `async` members, which this proposal does not include now (*Future directions*)
* `private` and `fileprivate` members, and members of such classes, because a generated header prints only declarations that all files in the module can access

**On a property or subscript, `@objcDirect` makes each accessor a direct entry point.** The compiler rejects `@objcDirect` on a single accessor, because `@objcDirect` changes all accessors together, as `@objc` does. An `@objc` property cannot expose one accessor without the other, and `@objc(name)` on an accessor only renames that accessor's selector. `@objcDirect` on a single accessor is not part of that model (*Direct accessors* in *Future directions*). An accessor with narrower access gets the narrower visibility. The generated header declares a `public private(set) var` property `readonly`, because the setter is hidden and never printed. An `internal(set)` setter is only in a header that includes internal declarations. `willSet` and `didSet` run when ObjC calls a direct setter.

**A subscript must have one index, because ObjC has no other form of subscript.**

**The compiler accepts each combination that the normal `@objc` checks accept, if *Semantics* gives no other rule.** A member cannot have both `@objcDirect` and `@nonobjc`. As with `@objc`, a member can be `@objcDirect` in an `@nonobjc` or `@objc` extension, or in a class with `@objcMembers`. A class method can be `static` or `class`, and it is always `final`. A direct member cannot be generic or `@backDeployed`, because the normal `@objc` checks reject both. In an `@objc` actor, a direct member must be `nonisolated`, because an actor-isolated `@objc` member must be `async`.

#### Overriding (2a)

**No subclass member can override a direct member, and a direct member cannot override another member.** An override never runs, because a call on a subclass instance still runs the superclass implementation. Outside an `@objc @implementation` extension, a direct method, property or subscript is implicitly `final`, as `static` members and members imported as `objc_direct` are. As a result, the compiler does the normal `final` checks. An override of a direct member is an error in every module:

```swift
class Base: NSObject {
  @objcDirect func greet() {}
  // note: instance method 'greet()' is implicitly 'final' because of '@objcDirect'
}
class Sub: Base {
  override func greet() {}
  // error: instance method overrides a 'final' instance method
}
```

**A `deinit` cannot be direct**, because it implements `-dealloc`, which always overrides the superclass's `-dealloc`.

**A direct member cannot be `open`**, because subclasses in other modules can override an `open` member. Write `public` instead. A member of an `@objc @implementation` extension follows the header's `objc_direct` declaration, which no subclass can override (*`@objc @implementation`*).

**A subclass cannot redeclare a direct convenience initializer**, although Swift usually lets a subclass redeclare a superclass's convenience initializer without `override`. The redeclaration has the same selector, and Clang rejects a redeclaration of a direct method in a subclass's `@interface`. As a result, the subclass's generated header does not compile. Also, ObjC calls to that selector still run the superclass's initializer. The redeclaration check compares Swift names, as Swift's override check does. As a result, the check also rejects a redeclaration that has another selector or that no header prints:

```swift
class Base: NSObject {
  init(value: Int) { super.init() }
  @objcDirect convenience init(twice: Int) { self.init(value: twice * 2) }
  // note: overridden declaration is here
}
class Sub: Base {
  init(twice: Int) { super.init(value: twice) }
  // error: initializer overrides an '@objcDirect' initializer [#ObjCDirect]
}
```

**A direct member cannot reuse a selector that its class or a superclass already declares.** The rule includes the selectors of property accessors, and declarations in extensions and ObjC categories. A direct member that reuses a selector of its own class redeclares the member that already has that selector. The normal `@objc` checks reject this redeclaration (1). A direct member that reuses a superclass's selector overrides the superclass's member under another Swift name, but a direct member cannot override another member. No subclass member, direct or plain, can use the selector of a direct member of a superclass.

**A plain member cannot use the selector of a direct method that the module's own header declares.** ObjC callers that import the header call the direct method statically. If a plain member uses the selector, these callers fail to link, or run an ObjC implementation while message sends run the Swift member. For the other methods of this header, a plain member can use the selector, to implement the method outside an `@objc @implementation`.

**The compiler rejects a reused selector when it finds the other declaration.** The other declaration can be in an extension of a class declared in ObjC or in another module. The rule has two exceptions:

- a declaration that the module cannot access, such as another module's `internal` member
- as with plain `@objc`, a declaration in another file of a build that is not whole-module and emits no module or header

For example:

```swift
class Base: NSObject {
  @objc func refresh() {}
}
class Cache: Base {
  @objc func reload() {}
}
extension Cache {
  @objc(reload) @objcDirect func reloadNow() {}
  // error: method 'reloadNow()' with Objective-C selector 'reload' conflicts
  //        with method 'reload()' with the same Objective-C selector
  @objc(refresh) @objcDirect func refreshNow() {}
  // error: method 'refreshNow()' with Objective-C selector 'refresh' conflicts
  //        with method 'refresh()' from superclass 'Base' with the same
  //        Objective-C selector
}
```

**Swift and Clang cannot reject a reused selector if they cannot find the other declaration, for example in a category in an ObjC implementation file.**

<!-- split: nnnn-objc-direct-split/01-uses-that-need-the-objc-runtime-2b.md -->

<!-- split: nnnn-objc-direct-split/02-initializers.md -->

<!-- split: nnnn-objc-direct-split/03-objc-implementation.md -->

<!-- split: nnnn-objc-direct-split/05-code-generation.md -->

<!-- split: nnnn-objc-direct-split/06-linking-and-visibility.md -->

<!-- split: nnnn-objc-direct-split/07-module-interfaces-and-serialization.md -->

<!-- split: nnnn-objc-direct-split/08-source-compatibility.md -->

<!-- split: nnnn-objc-direct-split/09-abi-compatibility.md -->

<!-- split: nnnn-objc-direct-split/10-implications-on-adoption.md -->

## Future directions

<!-- split: nnnn-objc-direct-split/11-future-directions.md -->

## Alternatives considered

<!-- split: nnnn-objc-direct-split/12-alternatives-considered.md -->

## Appendix: link errors

A direct symbol can cause these link errors:

| Linker error | Where | Cause |
|---|---|---|
| undefined symbol `-[C sel]`, without `D` | referenced from an ObjC object file | That translation unit did not use the flag. |
| undefined symbol `-[C sel]`, without `D` | referenced from a Swift object file | That module did not use the flag, which the feature enables and which a module without `@objcDirect` passes alone. Or the ObjC definition is in another image, where the default ABI hides it. |
| undefined symbol `_-[C sel]D` | referenced from any object file | The ObjC translation unit with the definition did not use the flag. Or the member is not exported, and the caller is in another image (*Linking and visibility*). A member declared in ObjC is exported only if its declaration has `visibility("default")`. An accessor declared in ObjC is exported only if Clang synthesizes it, or if its hand-written definition repeats the attribute. |
| duplicate symbol `_-[C sel]D` | defined in two object files | Two direct members with the same printed class name and selector, in same-named classes or in extensions of one class (*Linking and visibility*). |

## Appendix: violations that the compilers cannot diagnose

`@objcDirect` is a contract that no code uses the member dynamically (*Implications on adoption*). The compilers cannot diagnose these violations, among others:

| Violation | Result |
|---|---|
| `respondsToSelector:`, `class_getInstanceMethod`, `class_copyMethodList` or `class_copyPropertyList` | Finds no member, with no error. A feature check takes its other branch, and reflection skips the member. |
| A method that a framework finds by name, such as an XCTest `test…` method or `+keyPathsForValuesAffecting<Key>` | Never found, with no error. The test never runs, and the framework uses its default. |
| A method added with `class_addMethod` or `class_replaceMethod`, as by an SDK that swizzles | Found only by message sends, so direct calls skip the added method and the SDK's instrumentation. |
| A key-value observer registered with a string key path | Gets no change notifications. For a direct property implemented in Swift, a registration with `.initial` and `.new` together raises. |
| A partial mock or a zombie (`NSZombieEnabled`), whose class changes at run time | Direct calls do not go through the new class. The stub never runs. In an optimized build, a call on a zombie runs on the deallocated object without a report. |
| A selector from a string, as in `NSSelectorFromString` or `perform(_:)`, or in a nib or storyboard action | Fails at run time: a message finds no method. |
| A hand-written declaration of a direct member without `objc_direct`, such as a category in a private header | Fails at run time: a message finds no method. |
| For a direct property implemented in Swift: a string key, as in `value(forKey:)`, `NSPredicate(format:)`, `NSSortDescriptor(key:ascending:)` or a binding. Or a key path in a variable or passed to an unchecked API, such as `SortDescriptor`. | Fails at run time: key-value coding raises, or the key path's conversion to a string traps. |
| An `AnyObject` call or a message to an `id<Protocol>` receiver that finds another declaration of the selector. Without ARC, such a message to `id`, which Clang only warns about (under ARC, an error in every ObjC file that imports the direct declaration). | An unrecognized-selector exception on an instance that has only the direct member, or `nil` from an optional-chained call such as `o.lookup?()`. |
| A wrong-class receiver, typed as the member's class. Examples are proxies cast to the class, such as AppKit's `-animator` and UIKit's `+appearance` proxies, the object from `NSUndoManager`'s `prepareWithInvocationTarget:`, and `NSProxy` mocks. Also, a wrong object in an unchecked collection, such as an `NSArray<Item *>`. In Swift, also a proxy for a class declared in ObjC, which passes an `as?` cast. | Undefined behavior (*Receivers of the wrong class (2c)* in *Semantics*). Usually, the call reads incorrect data, writes into the proxy, or crashes. |

[se0160]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0160-objc-inference.md
[se0436]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0436-objc-implementation.md
[se0436-future]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0436-objc-implementation.md#extending-objc-capabilities-to-extend-objc-implementation-capabilities
[se0495]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0495-cdecl.md
[se0497]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0497-definition-visibility.md
[pr18]: https://github.com/llvm/llvm-project/pull/170618
[pr19]: https://github.com/llvm/llvm-project/pull/170619
