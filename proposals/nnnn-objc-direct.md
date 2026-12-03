# Direct dispatch for members of ObjC-exposed classes

* Proposal: [SE-NNNN](nnnn-objc-direct.md)
* Authors: [Peter Rong](https://github.com/DataCorrupted), [Sharon Xu](https://github.com/sharonxu)
* Review Manager: TBD
* Status: **Awaiting review**
* Implementation: [swiftlang/swift#91894](https://github.com/swiftlang/swift/pull/91894)
* Experimental Feature Flag: `ObjCDirect`
* Review: ([first pitch](https://forums.swift.org/t/pitch-introduce-objc-direct-attribute/65138)) ([second pitch](https://forums.swift.org/t/pitch-2-objcdirect-direct-dispatch-for-objective-c-exposed-methods/89708))

## Summary of changes

`@objcDirect` lets ObjC call a method, property or subscript of an ObjC-exposed class directly, as a C function, with no selector or runtime metadata. Nothing can override a direct member or find it at run time. `@objc @implementation` can now implement most of a header's `objc_direct` members, other than initializers.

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

`@objc` sets exposure and dispatch together. As a result, a member that only ObjC code in the same image calls still has runtime metadata that no lookup uses. An *image* is an executable, a dynamic library or a loadable bundle. **A direct member has no method-list or property-list entry, no method type encoding, and no selector reference.** If no code calls a direct member with a hidden entry point, an optimized build linked with `-dead_strip` removes this entry point. The method-list entry of an `@objc` member that is not direct keeps that member in the image. The size decrease is largest for direct members that are not `public` (*Implications on adoption*). A `public` direct member of a dynamic library can increase the size of the library and of its clients.

## Background: the direct-method ABI

Clang's `objc_direct` attribute (Clang 10, 2020) changes a method call into a C call to the implementation, with no selector and no runtime metadata. To keep the semantics of a message send, some code must return zero for a `nil` receiver. Before a class method runs, some code must make sure that the runtime prepared (*realized*) the class. Clang 23 adds a second ABI, which only `-fobjc-direct-precondition-thunk` enables ([LLVM RFC][llvm-rfc], [#170616][pr16], [#170618][pr18]). In the second ABI, each caller does the `nil` check and the class realization in a small *precondition thunk* that Clang emits.

| | Default ABI | Precondition-thunk ABI (Clang 23, with the flag) |
|---|---|---|
| Symbol | `\01-[Class sel]`, always hidden | `-[Class sel]D`, hidden if the declaration has no visibility attribute |
| `nil` check | in the callee, always | in the caller's `-[Class sel]D_thunk`, unless Clang can prove that the receiver is not `nil` |
| Class realization and initialization | in the callee, always | in the same thunk |

With the precondition-thunk ABI, Swift needs to emit only the implementation. The default ABI hides each direct symbol, so a library cannot export a direct member. In the default ABI, each Swift implementation must do the `nil` check, and a class method must also make sure that its class is realized.

[llvm-rfc]: https://discourse.llvm.org/t/rfc-optimizing-code-size-of-objc-direct-by-exposing-function-symbols-and-moving-nil-checks-to-thunks/88866
[pr16]: https://github.com/llvm/llvm-project/pull/170616

## Proposed solution

`@objcDirect` is a new attribute for a method, property or subscript of a class exposed to ObjC:

```swift
@objc public final class Cache: NSObject {
  @objcDirect var capacity: Int

  @objc       init(capacity: Int) { … }

  @objcDirect subscript(index: Int) -> NSObject? { … }

  @objcDirect func lookup(_ key: String) -> NSObject? { … }
  @objc       func refresh() { … }
}
```

A direct member has no override and no method-list or property-list entry, and each caller calls its one symbol. `@objcDirect` follows these rules ([*Semantics*](#semantics)):

1. **`@objcDirect` includes `@objc`.** On a member that is not exposed, `@objcDirect` adds the exposure, and the compiler does the normal `@objc` checks.
2. **`@objcDirect` gives static dispatch.** The compilers (Swift and Clang) bind each call, from Swift or ObjC, to the member's one implementation at compile time, and not at run time:
   - **(2a) No override.** An override runs only through dynamic dispatch, but a direct member has no vtable or method-list entry. As a result, no subclass member can override a direct member in any module, and a direct member cannot override another member.
   - **(2b) No runtime lookup.** No use through the ObjC runtime can find a direct member, because the member has no selector reference, method-list entry or property-list entry. Runtime uses include `#selector`, `#keyPath`, key-value coding and observing, `AnyObject` lookup, a witness of an `@objc` protocol requirement, `perform(_:)`, `respondsToSelector:`, swizzling and runtime introspection. The compiler diagnoses the uses that it can find (*Uses that need the ObjC runtime (2b)* in *Semantics*).
   - **(2c) No forwarding.** A direct call runs the member's implementation on any receiver. As a result, a call on a receiver of the wrong class, such as a proxy, is undefined behavior.

The generated header declares each direct member with Clang's `objc_direct` attribute, through the macros `SWIFT_OBJC_DIRECT` and `SWIFT_OBJC_DIRECT_PROPERTY`:

```objc
@interface Cache : NSObject
@property (nonatomic, SWIFT_OBJC_DIRECT_PROPERTY) NSInteger capacity;

- (nonnull instancetype)initWithCapacity:(NSInteger)capacity OBJC_DESIGNATED_INITIALIZER;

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

define hidden ptr  @"-[Cache objectAtIndexedSubscript:]D"(ptr %0, i64 %1)

define hidden ptr  @"-[Cache lookup:]D"(ptr %0, ptr %1)
```

ObjC source does not change. `[cache lookup:key]` compiles to a direct call, but `[cache refresh]` stays a message send. In this proposal, a *plain* member or accessor, such as `refresh`, is exposed to ObjC, but is not direct.

Because `Cache`'s direct members are `internal`, the compiler hides their symbols, and code in another image cannot link against them. We designed `@objcDirect` for an `internal` direct member that ObjC code in the same image calls. An app's generated header declares these members by default, but a library's ObjC code needs a header that includes `internal` declarations (*Linking and visibility*).

To call a direct member, ObjC code must use `-fobjc-direct-precondition-thunk` ([*Linking and visibility*](#linking-and-visibility)).

## Detailed design

### Semantics

**A direct member keeps the semantics of an `@objc` member, except for the rules (2a), (2b) and (2c) of *Proposed solution*.**

#### Exposure to ObjC (1)

**`@objcDirect` exposes the member to ObjC, and the compiler does the normal `@objc` checks.** The rules for direct members that an ObjC header declares and Swift implements are in *`@objc @implementation`*.

**A direct member can be a method (instance or class method), property or subscript, in a class or an extension of it.** The class must be exposed to ObjC and declared at file scope or in ObjC. The compiler rejects `@objcDirect` on:

* global functions, and members of a struct, enum or protocol
* members of a class that is not exposed to ObjC, such as a generic class or a class with no ObjC ancestor
* members of a local class, which no header prints
* members of a nested class declared in Swift (*Members of nested classes* in *Future directions*)
* `async` members, which this proposal does not include now (*Future directions*)
* `private` and `fileprivate` members, and members of such classes, because a generated header prints only declarations that all files in the module can access
* a single accessor, or a subscript with more than one index
* `@nonobjc` members, actor-isolated members, and members that the normal `@objc` checks reject
* initializers, `deinit` and overrides (*Overriding (2a)*)
* `open` members outside an `@objc @implementation` extension (*Overriding (2a)*)
* `dynamic` and `@NSManaged` members, replacements, `@IBAction`, `@IBSegueAction`, `@IBOutlet`, `@IBInspectable` and `@GKInspectable` members, and witnesses of `@objc` protocol requirements (*Uses that need the ObjC runtime (2b)*)

**On a property or subscript, `@objcDirect` makes each accessor a direct entry point.** The compiler rejects `@objcDirect` on a single accessor, because `@objcDirect` changes all accessors together, as `@objc` does. An `@objc` property cannot expose one accessor without the other, and `@objc(name)` on an accessor only renames that accessor's selector (*Direct accessors* in *Future directions*). An accessor with narrower access gets the narrower visibility. The generated header declares a `public private(set) var` property `readonly`, because the header never prints the hidden setter. An `internal(set)` setter is only in a header that includes internal declarations. `willSet` and `didSet` run when ObjC calls a direct setter.

**A subscript must have one index, because ObjC has no other form of subscript.**

**The compiler accepts each combination that the normal `@objc` checks accept, if *Semantics* gives no other rule.** As with `@objc`, a member can be `@objcDirect` in an `@nonobjc` or `@objc` extension, or in a class with `@objcMembers`. A class method can be `static` or `class`. In an `@objc` actor, a direct member must be `nonisolated`, because an actor-isolated `@objc` member must be `async`.

#### Overriding (2a)

**No subclass member can override a direct member, and a direct member cannot override another member.** An override never runs, because a call on a subclass instance still runs the superclass implementation. Outside an `@objc @implementation` extension, a direct member is implicitly `final`, as `static` members and members imported as `objc_direct` are. As a result, the compiler does the normal `final` checks in every module:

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

**A Swift initializer or `deinit` cannot be direct.** A `deinit` implements `-dealloc`, which always overrides the superclass's `-dealloc`. ObjC code can call a direct initializer statically on an instance of a subclass, which skips the subclass's initialization and leaves its stored properties uninitialized. Direct initializers need many rules to prevent this skip, for example different rules for designated, convenience and `required` initializers. This proposal does not include direct initializers, because these rules make the attribute less easy to use (*Direct initializers* in *Future directions*). Write `@objc` on an initializer that ObjC code calls.

**A direct member outside an `@objc @implementation` extension cannot be `open`.** Write `public` instead. A member of an `@objc @implementation` extension follows the header's `objc_direct` declaration, which no subclass can override (*`@objc @implementation`*).

**A direct member cannot reuse a selector that its class or a superclass already declares.** The reuse rule includes the selectors of property accessors, and declarations in extensions and ObjC categories. A direct member that reuses a superclass's selector overrides the superclass's member under another Swift name, but a direct member cannot override another member. No subclass member, direct or plain, can use the selector of a direct member of a superclass.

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

**A plain method cannot use the selector of a direct method that the module's own header declares.** ObjC callers that import the header call the direct method statically. If a plain method uses the selector, these callers fail to link, or run an ObjC implementation, but message sends run the Swift member. For the other methods of this header, a plain member can use the selector, to implement the method outside an `@objc @implementation`.

**The compiler rejects a reused selector when it finds the other declaration.** The other declaration can be in an extension of a class declared in ObjC or in another module. The compiler does not find the other declaration in two cases:

- a declaration that the module cannot access, such as another module's `internal` member
- as with plain `@objc`, a declaration in another file of a build that is not whole-module and emits no module or header

**Swift and Clang cannot reject a reused selector if they cannot find the other declaration, for example in a category in an ObjC implementation file.**

#### Uses that need the ObjC runtime (2b)

**No runtime lookup finds a direct member.** Code that uses the member through the runtime fails at run time, or operates with no error as if the member is not there. The checks below change these failures into compile-time diagnostics.

**A check of a use is an error if the use cannot be older than the attribute, or if no correct code has the use.** A direct member that Swift declares cannot be older than the attribute. As a result, each new check of its uses is an error in every module. A direct member that the module implements with `@objc @implementation` must have `@objcDirect`, so each new check of its uses is also an error. For the other members declared `objc_direct` in ObjC, a check is a *staged warning* if some older code with the use operates correctly. For example, a `#selector` can give only a selector name to a log. A staged warning is in the `ObjCDirect` group, and becomes an error in every module in the next language mode. Each rejection that the table below and the key-value table do not show is an error. The table below shows if each other diagnostic is an error or a warning:

| Diagnostic | Declared in Swift, or implemented with `@objc @implementation` in this module | Declared `objc_direct` in ObjC and not implemented in Swift in this module |
|---|---|---|
| An override, or a reuse of the member's selector (2a) | Error | Error |
| A plain method with the selector of a direct method in the module's own header, or a use through `AnyObject` that finds only direct members | Error | Error |
| `#selector`, `#keyPath`, an `@objc` protocol witness, or `@_dynamicReplacement(for:)` | Error | Staged warning |
| A key path literal to `observe(_:options:changeHandler:)` or `publisher(for:options:)` | Error | Warning in the `ObjCDirect` group, in every language mode |
| A Swift subclass of a class with a direct designated initializer, if the subclass declares a stored property or a designated initializer (*Initializers*) | Not applicable | Staged warning |
| A `Selector("…")` that names only direct members, which gets the warning for a selector that no method declares | Warning, not in the `ObjCDirect` group | Warning, not in the `ObjCDirect` group |
| A directness or accessor selector that does not match the header (*`@objc @implementation`*) | Error | Not applicable |
| A hidden Swift implementation of a member that the header exports (*`@objc @implementation`*) | Warning in the `ObjCDirect` group, in every language mode | Not applicable |

**The `ObjCDirect` warnings are on by default in a module with the feature, and off by default in a module without the feature.** `-Wwarning ObjCDirect` enables the warnings, and `-Werror ObjCDirect` makes the warnings errors. The warnings are off without the feature, so that a change of Clang's default ABI has no effect on Swift modules (*Implications on adoption*). If the precondition-thunk ABI enabled the warnings, the change of Clang's default would enable them in every module. Then a module with `-warnings-as-errors` would fail to build if it has a use that the warnings find.

**A direct member cannot have an attribute or a use that needs the ObjC runtime to find or replace it by selector.** A direct member cannot be an `@IBAction` or `@IBSegueAction` method, because a nib or storyboard calls the action by selector. Also, a direct member cannot be `dynamic`, written or from `@NSManaged`, and cannot replace or have a replacement through `@_dynamicReplacement(for:)`. `-enable-implicit-dynamic`, which tools such as previews use, skips direct members, so a module with direct members still builds with this flag.

**`AnyObject` lookup skips direct members, because a call through `AnyObject` is a message send.** A use that finds only a direct member is an error. A use that also finds a plain member with the same selector compiles, and can fail at run time (*Appendix: violations that the compilers cannot diagnose*).

**A direct member cannot witness an `@objc` protocol requirement, required or optional.** A direct member can still witness a Swift protocol requirement, which Swift calls through a witness table. Under another Swift name, a direct member cannot have the selector of a requirement of an `@objc` protocol that its class or a superclass adopts. An example is `NSObjectProtocol`'s `hash`. A generated header with a direct method that implements a protocol requirement does not compile, because Clang rejects this method:

```swift
class Item: NSObject {
  @objc(hash) @objcDirect func myHash() -> Int { 0 }
  // error: instance method 'myHash()' cannot be '@objcDirect': its Objective-C
  //        selector 'hash' is a requirement of protocol 'NSObjectProtocol', and
  //        a method that implements a protocol requirement cannot be direct
}
```

**The compiler checks each use of a direct property through key-value coding that it can find:**

| Use | Declared in Swift, or implemented with `@objc @implementation` in this module | Declared `objc_direct` in ObjC and not implemented in Swift in this module |
|---|---|---|
| `@IBOutlet`, `@IBInspectable` or `@GKInspectable` | Error | Not applicable |
| `#keyPath` | Error | Staged warning |
| A key path literal to `observe(_:options:changeHandler:)` or `publisher(for:options:)` | Error | Warning in the `ObjCDirect` group, in every language mode |
| A key path literal to `NSSortDescriptor(keyPath:ascending:)`, `NSExpression(forKeyPath:)`, or a method that sends change notifications by hand, such as `willChangeValue(for:)` | Error | Accepted |
| A key path that only Swift uses, such as with `KeyPathComparator` | Accepted | Accepted |
| Key-value coding at run time | Raises `NSUnknownKeyException` | Can use the instance variable of an ObjC implementation |

**A direct setter sends no automatic change notifications.** But an ObjC setter can send the notifications by hand, and an observation of the property then operates correctly. As a result, for a property declared `objc_direct` in ObjC and not implemented in Swift in this module, the check of `observe(_:options:changeHandler:)` and `publisher(for:options:)` stays a warning in every language mode. A key path through a property that Swift declares has no key-value coding string, so each key-value API traps on it. For a property that Swift declares, the check of `NSSortDescriptor` and `NSExpression` rejects no correct code. Without a compile-time check, a key-value API can trap late, for example in a sort that runs rarely. A key-value trap message does not say that the property is direct. A key path through a property declared `objc_direct` in ObjC keeps its string. The compiler still diagnoses a `#keyPath` through a property declared `objc_direct` in ObjC, because any string-keyed API can take its string, such as `setValue(_:forKey:)`.

**A direct stored property that Swift implements has an instance variable with an empty type encoding, so key-value coding raises.** Through the instance variable, key-value coding could skip `willSet` and `didSet`. Key-value coding could also store an object without a retain, because a Swift class gives the runtime no instance-variable layout. An observation with `.initial` and `.new` together raises. `@objc dynamic` stays recommended for key-value observing.

#### Receivers of the wrong class (2c)

**A direct call runs the member's implementation on any receiver.** If the receiver is not an instance of the member's class, the behavior is undefined. A message send forwards in this case, or raises an unrecognized-selector exception that code can catch. Clang rejects direct calls on `id` and `super` receivers, and on `Class` receivers other than `self` under ARC. As a result, a wrong-class receiver can only have the member's class as its static type. An example is a proxy cast to that class (*Appendix: violations that the compilers cannot diagnose*).

#### Initializers

**The rules in this section are for direct initializers declared in ObjC, because a Swift initializer cannot be direct** (*Overriding (2a)*).

**The compiler diagnoses a Swift subclass of an ObjC class that has a direct designated initializer.** The diagnostic also applies to an `@objc @implementation` of the subclass, and to a direct designated initializer that an ObjC ancestor declares. ObjC code can run a direct designated initializer statically on a subclass instance, and skip the subclass's initialization. An example is a factory `+[Base make]` that calls `-[Base initWithSeed:]D`. The subclass check skips direct convenience initializers, because an ObjC convenience initializer must delegate by a message to `self`, which runs the subclass's initialization. The subclass check also skips a subclass that declares no stored property and no designated initializer, because this subclass adds no initialization to skip. A Swift superclass of this subclass gets the diagnostic if the superclass adds initialization. A subclass with a stored property keeps the diagnostic, also if the property has an initial value, because the subclass's initializer sets this value.

**A Swift `self.init` calls a direct designated initializer declared in ObjC statically on an instance whose class is the declaring class.** A message send to the initializer fails, because it has no method-list entry. Without the flag, the Swift caller and the ObjC definition must be in the same image, because the default ABI hides the symbol. On a subclass instance:

* If a class below the declaring class implements the selector, this `self.init` sends the message. If this subclass inherits the initializer, its synthesized override runs. If not, the subclass's stub for the initializer runs and traps.
* In the other cases, this `self.init` calls the initializer statically, as ObjC does.

**A Swift `self.init` calls a direct convenience initializer or class factory declared in ObjC statically, as ObjC does.**

**Until the next language mode, the subclass check only warns** (*Uses that need the ObjC runtime (2b)*). But if the module's generated header declares a subclass that the check diagnoses, the header redeclares the direct initializer in this subclass, and Clang rejects this redeclaration. As a result, each ObjC file that imports the header fails to compile, also in a framework's clients. Without the feature, no Swift warning gives the cause of the failure. The generated header does not redeclare the inherited direct initializer in a subclass that declares no stored property and no designated initializer. A `private` or `fileprivate` subclass stays out of the generated header.

**The subclass check skips a direct initializer that a category declares on a class whose header marks no designated initializer.** Swift imports this initializer as designated. But a check that includes it rejects every Swift subclass of the class when a category in any module declares one. A direct initializer that a category declares can still skip a subclass's initialization (*Initializers declared direct in ObjC categories* in *Future directions*).

#### `@objc @implementation`

**In an `@objc @implementation` extension, a direct member must match the header, because every caller compiles against it.** The implementation of a method is `@objcDirect` if, and only if, its header declaration is `objc_direct`. If the implementation does not match, the header's callers and the Swift implementation use different ABIs for the member. As a result, a direct call fails to link, or a message send finds no method:

```objc
@interface Widget : NSObject
- (int)plainMethod;
- (int)directMethod __attribute__((objc_direct));
@property (direct, readonly, getter=isDirty) BOOL dirty;
@end
```

```swift
@objc @implementation extension Widget {
  func plainMethod() -> Int32 { 2 }
  @objcDirect func directMethod() -> Int32 { 1 }
  @objc(dirty) @objcDirect var isDirty: Bool { @objc(isDirty) get { false } }
}
```

**The implementation of a property or subscript is `@objcDirect` if, and only if, the header property is direct.** A header property is direct if the header marks it `direct`, or if all of its accessors are direct. A subscript is direct if its getter is direct, because the getter is its Clang declaration. An accessor that the header declares is direct if, and only if, Clang emits it as direct. An accessor without its own declaration follows its property. If the header redeclares the getter of a `direct` readonly property without `objc_direct`, the implementation must be plain, because Clang emits a plain getter.

**Swift cannot implement a header property with one direct and one plain accessor, such as a readwrite `@property` with an `objc_direct` redeclaration of its getter.** Subscripts have the same rule. The implementation must match each accessor's directness, not the property's. `@objcDirect` makes both accessors direct. As a result, the compiler rejects the implementation, with or without `@objcDirect`. The error recommends a declaration of the member in a named category that ObjC implements.

**Renamed accessors (`getter=`, `setter=`) must also match, because a call to a direct accessor uses a symbol that contains its selector.** A direct accessor whose selector does not match the header's is an error, and a fix-it adds the header's selector. In the example, `isDirty` is the imported Swift name, `@objc(dirty)` keeps the ObjC property name, and the getter's `@objc(isDirty)` gives the selector in `-[Widget isDirty]D`. A stored property cannot rename its accessors. As a result, if the header renames a stored property's accessors, the error recommends a computed property.

**A member of an `@objc @implementation` extension does not become `final`.** Under [SE-0436][se0436], a `final` member is Swift-only, `@nonobjc` by default, and does not implement the header's declaration of the same name. A note on the missing-implementation error has a fix-it that removes the `final`. A direct class method that implements the header's uses `class`, because `static` includes `final`. A fix-it replaces `static` with `class`. If the header declares no member of the same name, a `final` member with `@objcDirect` is an extra member. Because `@objcDirect` includes `@objc`, ObjC code can call the direct entry point of the extra member through the generated header.

**[SE-0436][se0436] makes the `@objc` members of an `@objc @implementation` extension implicitly `dynamic`, but not its direct members.** A direct member keeps the direct-method ABI of its header declaration.

**Under [SE-0436][se0436], a `private` or `fileprivate` stored property or helper of an `@objc @implementation` extension is implicitly `@objc`.** As a result, the member gets method-list entries, and the class's direct members also access it by message send. `final` keeps the member Swift-only.

**Swift cannot implement a header's direct initializer, because a Swift initializer cannot be direct** (*Overriding (2a)*). The compiler rejects each implementation, with or without `@objcDirect`. An initializer that an `objc_direct_members` block declares is also direct. A note on the rejection, or on the missing-implementation error, gives two solutions:

* Declare the initializer in a named category that ObjC implements. The ABI does not change, because the direct symbol contains no category name. An ObjC category initializer can use only members that a header declares, so a header must declare each Swift member that the initializer uses.
* Remove `objc_direct` from the initializer, or declare the initializer outside the `objc_direct_members` block. Then ObjC callers send a message. For a library, each change breaks the ABI for clients that call the direct symbol (*ABI compatibility*).

**A direct class factory that Swift imports as an initializer has one more solution.** The header renames the factory for Swift with `NS_SWIFT_NAME`, so that Swift imports it as a class method. A direct class method then implements the factory.

**In an `@objc @implementation`, the direct entry point's visibility comes from the Swift member's access, not from the header.** For an `objc_direct` header member with `visibility("default")`, a Swift implementation exports the symbol only if the Swift member is `public` or the module uses `-enable-testing`. The compiler warns about this member if it is not `public`, and a fix-it makes it `public` (*Visibility from the header* in *Future directions*). A Swift implementation that is not `public` is a common error, because a Swift member is `internal` by default. With a hidden Swift implementation, only the builds of the library's clients fail to link, often after the library ships. The warning about a hidden Swift implementation stays a warning in every language mode, because an implementation that no other image calls operates correctly.

**When a class moves to `@objc @implementation`, a client's key-value coding on the class's direct properties raises `NSUnknownKeyException`** (*Uses that need the ObjC runtime (2b)*).

**The checks of `@objc` protocol witnesses and replacements use the directness of a header member, not of each accessor.** As a result, these checks accept a plain property or subscript with one direct accessor. Few headers declare these members, and Swift's `@objcDirect` cannot make one. A call to the direct accessor through an `@objc` protocol raises an unrecognized-selector exception, or returns `nil` for an optional requirement. A `@_dynamicReplacement(for:)` of the member does not change the direct calls.

**The Swift implementation of a header's direct completion-handler method has a completion-handler parameter, and is not `async`.** An `async` member cannot implement a direct completion-handler method, because an `async` member cannot be direct now (*Exposure to ObjC (1)*).

### Code generation

**A direct member uses the `@objc` thunk that Swift already emits as its ObjC entry point.** Only the thunk's symbol, signature and linkage change. Swift emits the thunk under the direct name, without `_cmd`, with the visibility of *Linking and visibility*, and outside the class's runtime metadata.

**Swift calls the native entry point of a direct member of a class declared in Swift statically, also through `super` and from a protocol witness.**

**In the module that implements an `@objc @implementation` class, Swift calls a direct member's native entry point.** As [SE-0436][se0436] specifies, other members call each other through `objc_msgSend`, but a direct member has no dynamic dispatch to keep. Calls to a direct member of an `@objc @implementation` class use Clang's precondition thunk instead in these cases:

- calls from another module, or from code that another module can inline, such as an `@inlinable` function or the witness of a `public` protocol conformance
- calls when the member's Swift signature is different from the header's
- `await` calls to the imported `async` form of a direct completion-handler method

**A direct member's symbol is `-[Class sel]D` for an instance member and `+[Class sel]D` for a class member**, as in `-fobjc-direct-precondition-thunk`. `Class` is the printed `@interface` name, not the module-qualified runtime name that `SWIFT_CLASS("_TtC…")` gives the class (*Linking and visibility*). For a class declared in Swift, the printed name is its `@objc(Name)` or, without one, its Swift name. For a renamed selector, a renamed class and a `throws` method:

```llvm
define hidden void @"-[PlainClass renamedSelector]D"(ptr %0)           ; @objc(renamedSelector)
define hidden void @"-[CustomName ping]D"(ptr %0)                       ; @objc(CustomName) class
define hidden ptr  @"-[Throwing throwableWithCond:error:]D"(ptr %0, i64 %1, ptr %2)
```

**Each accessor's symbol uses its own selector**, as in `-[Cache isFull]D` for `@objcDirect var full: Bool { @objc(isFull) get { … } }`. A class property's accessors are class methods, such as `+[Cache defaultCapacity]D`.

**A direct member declared in an extension gets the same kind of symbol, with no category name**, as in Clang. As in Clang, an extension or `@objc @implementation` category with only direct `@objc` members and no `@objc` protocols registers no category at run time.

**The generated header marks each direct method with the macro `SWIFT_OBJC_DIRECT` and each direct property with `SWIFT_OBJC_DIRECT_PROPERTY`.** The header's preamble defines the two macros as `__attribute__((objc_direct))` and `direct` where Clang supports `objc_direct`. In other places, the macros are empty. With empty macros, an ObjC call to a direct member compiles to a message send that finds no method at run time. `SWIFT_OBJC_DIRECT_PROPERTY` is last in the attribute list, where an empty expansion still parses. For a property, a class property and a subscript:

```objc
@property (nonatomic, readonly, SWIFT_OBJC_DIRECT_PROPERTY) NSInteger hits;
SWIFT_CLASS_PROPERTY(@property (nonatomic, class, readonly, SWIFT_OBJC_DIRECT_PROPERTY) NSInteger defaultCapacity;)
+ (NSInteger)defaultCapacity SWIFT_WARN_UNUSED_RESULT SWIFT_OBJC_DIRECT;
- (NSObject * _Nullable)objectForKeyedSubscript:(NSString * _Nonnull)key SWIFT_WARN_UNUSED_RESULT SWIFT_OBJC_DIRECT;
```

**An ObjC caller of a direct member keeps a message send's semantics, except for dispatch.** A direct call on a `nil` receiver evaluates its arguments one time and returns zero, struct results included. The call does not write out-parameters or call block arguments. The caller's precondition thunk returns zero for a `nil` receiver, and realizes and initializes the class of a class method (*Background: the direct-method ABI*). As a result, the direct entry point does not check its receiver for `nil`, or a class method's class for realization and initialization. Direct methods in the `alloc`, `new`, `copy` and `mutableCopy` families keep their ownership conventions, and the `@objc` thunk's Swift 6 isolation check stays.

### Linking and visibility

**Visibility follows access.** The compiler exports a direct entry point, with default visibility, if the member is `public` and its class is `public` or `open`. An `@_spi` group does not change this rule, because Swift exports the symbols of `@_spi` declarations as it exports other `public` symbols. The compiler hides every other direct entry point, except under `-enable-testing`. `-enable-testing` also exports the direct entry points of `internal` and `package` members, a `public` member of an `internal` or `package` class included. But `-enable-testing` does not export the entry point of a `private(set)` or `fileprivate(set)` setter. `-emit-tbd` lists each exported direct entry point, `@_originallyDefinedIn` gives it the linker directives of the class's other symbols, and an exported-symbols list must include it.

**ObjC code in another image can call only an exported direct member.** For example, ObjC code cannot call a `package` member from another dynamic library of the same package. Under `-enable-testing`, an ObjC test bundle linked with `-bundle_loader` can call `internal` and `package` direct members. Without `-enable-testing`, these calls fail to link, but message sends to plain members still work. A `package` direct member works for ObjC code that links statically into the same image.

**When ObjC code declares a Swift member by hand, a direct member needs `objc_direct`, but a plain member needs no attribute.** Without `objc_direct`, an ObjC call to a direct member is a message send, which finds no method at run time (2b). By default, a generated header shows `internal` declarations only for a program, an app extension or a module with a bridging header. The header of an app extension built as an app-extension library shows only `public` declarations. A library's header shows only `public` declarations, because the library's clients also import it.

**Until build tools generate an internal header, a library's ObjC code needs a second generated header or hand-written declarations** (*Implications on adoption*, step 4). No check compares a hand-written declaration with the Swift member.

**A direct symbol is not qualified by its module.** Swift's runtime class names are module-qualified unless the class has `@objc(Name)`, so `LibA.Foo` and `LibB.Foo` can be linked. But a direct symbol is not qualified, to maintain Clang's ABI. As a result, `LibA.Foo.bar` and `LibB.Foo.bar` both have the symbol `-[Foo bar]D` and can collide during linking, even when the members are `internal`. Hidden direct symbols collide when the linker links modules statically into one image. Direct members in extensions collide in the same way. ObjC has the same problem for classes declared in ObjC and for Swift classes named with `@objc(Name)`. Class names and category-method selectors share one namespace per process, and ObjC code prevents collisions with prefixes on those names.

**Across images, a direct-symbol collision is silent and runs one image's code on another image's object.** If two libraries each export `-[Foo bar]D` for their own `Foo`, ObjC code that calls both links without a warning. Both calls bind to the library that the linker finds first. An image's own `-[Foo bar]D`, even a hidden one, captures the image's calls to a library's `-[Foo bar]D`, with no error. To avoid collisions, give each class with direct members a unique, prefixed ObjC name with `@objc(Name)` (*Implications on adoption*, step 5). Also prefix the selectors of direct members in extensions of classes that you do not own (*Qualifying direct symbols by module* in *Future directions*).

**The experimental feature `ObjCDirect` enables `@objcDirect`, and needs `-Xcc -fobjc-direct-precondition-thunk`.** Without the flag, the compiler gives an error, because the flag is a build-wide setting in a build that uses `@objcDirect` (*Implications on adoption*). The feature does not enable the flag, so that the options of each module show its direct-method ABI, as in ObjC. Each ObjC translation unit that calls a direct member must also use `-fobjc-direct-precondition-thunk`. The `ObjCDirect` warnings are on by default in a module with the feature (*Uses that need the ObjC runtime (2b)*).

**Swift always emits a direct member with the precondition-thunk ABI, as `-[Class sel]D`.** The flag selects only the ABI of Swift's calls to members declared `objc_direct` in ObjC. A Swift caller of a direct method declared in ObjC must use the flag if, and only if, the definition uses the precondition-thunk ABI. A Swift definition in `@objc @implementation` always uses the precondition-thunk ABI. An ObjC definition uses the precondition-thunk ABI only with the flag. The flag rule applies with or without the feature, also to calls in inlined code. The compiler accepts `-Xcc -fobjc-direct-precondition-thunk` without the feature, so that ObjC code can use the precondition-thunk ABI before a Swift module that calls it uses `@objcDirect`.

### Module interfaces and serialization

**The compiler serializes `@objcDirect` in binary modules and prints it in textual interfaces.** While the feature is experimental, a module interface records the feature in its `swift-module-flags`, so that the interface rebuilds without other options. The compiler prints each direct method, property or subscript with the implicit `final` that prevents overrides (2a). `$ObjCDirect` guards each declaration that uses `@objcDirect`. In the `#else` branch, the interface repeats the declaration with `@nonobjc` in place of `@objc @objcDirect`. Interfaces use the same mechanism for `@c`, with `@_cdecl` in the `#else` copy. The example class is not `final`:

```swift
// swift-module-flags: -target arm64-apple-macosx14.0 -enable-objc-interop -enable-library-evolution -language-mode 5 -enable-experimental-feature ObjCDirect -module-name Mod
@_inheritsConvenienceInitializers @objc public class Cache : ObjectiveC::NSObject {
  #if compiler(>=5.3) && $ObjCDirect
  @objc @objcDirect final public func lookup(_ key: Swift::String) -> ObjectiveC::NSObject?
  #else
  @nonobjc final public func lookup(_ key: Swift::String) -> ObjectiveC::NSObject?
  #endif
  …
}
```

**A compiler without `$ObjCDirect` reads the `#else` copy, and its clients call the member's native entry point.** The native entry point has the same symbol for clients of both compilers. Because the copy is `@nonobjc` and `final`, a compiler without `$ObjCDirect` also rejects overrides of the member and `#selector` references to it. As a result, a library can use `@objcDirect` on its public API and still support clients of older compilers.

**A module interface does not record `-fobjc-direct-precondition-thunk`, because each client's own flag controls its inlined calls to ObjC direct methods** (*Linking and visibility*). As a result, a compiler that builds a module interface does not need the flag, also if the interface records the feature.

## Source compatibility

In current language modes, code without the `ObjCDirect` feature or `-fobjc-direct-precondition-thunk` gets only these changes that can affect if it compiles, links or runs correctly:

* warnings that `-Wwarning ObjCDirect` can enable
* a warning for a `Selector("…")` that names only direct members, in place of the warning that recommends `#selector`
* an error for an `AnyObject` lookup of a header property that the header does not mark `direct`, but whose accessors are all direct
* an error for an `@objc @implementation` member whose directness does not match its header declaration, or whose header declaration has one direct and one plain accessor
* an error for a plain method with the selector of a direct method in the module's own header
* a static call for a `self.init` delegation to an imported direct initializer, or to the copy of one that Swift gives an imported subclass
* an error for a custom attribute `@objcDirect`, such as a property wrapper or a macro, unless the code writes `@MyModule.objcDirect`. Each new built-in attribute has this effect on a custom attribute with the same name.

The errors for an `@objc @implementation` member and a plain method reject only incorrect code. In the rejected code, a direct call fails to link, or direct calls and message sends run different implementations. The error for an `AnyObject` lookup rejects a lookup that returns `nil` for each instance of the property's class.

The static `self.init` call replaces the old message send, which fails with an unrecognized selector. But a designated initializer still sends the message on an instance of a subclass that overrides it (*Initializers* in *Semantics*). The static call needs the initializer's symbol, also if the delegation never runs. As a result, a delegation to an initializer in another image can now fail to link.

Code built with `-fobjc-direct-precondition-thunk`, with or without the feature, must also follow the flag rule of *Linking and visibility*.

The `ObjCDirect` feature also enables the warnings of the `ObjCDirect` group (*Uses that need the ObjC runtime (2b)*).

No upcoming feature flag is necessary, because `-Werror ObjCDirect` makes the staged warnings errors early. `-Werror ObjCDirect` also makes the other warnings of the group errors.

A direct member with a common selector, such as `title`, also breaks ObjC source. Under ARC, `[obj title]` on an `id` receiver becomes a Clang error in every ObjC file that imports the direct declaration. Clang also rejects `[obj title]` if `obj` is an instance of an unrelated class (*Implications on adoption*, step 6).

## ABI compatibility

The proposal changes code generation only for declarations with `@objcDirect`, and for uses of members imported as `objc_direct`. In a module built with `-fobjc-direct-precondition-thunk`, a call to an imported direct member goes through Clang's precondition thunk to the direct symbol. When Clang makes the precondition-thunk ABI its default, code that a new toolchain compiles references the direct symbols without the flag. A static library or an object file that an older Clang compiled without the flag then needs a rebuild.

**An added or removed `@objcDirect` changes the member's ObjC ABI.** The symbol changes, and the member leaves or returns to the method list (and, for a property, the property list). Calls change between message sends and direct calls.

| Change | ObjC client built against the previous version | Swift client built against the previous version |
|---|---|---|
| Add `@objcDirect` to a plain `@objc` member | Launches, then raises an unrecognized-selector exception at the first call. | Static calls work if the member was already `final`. If not, with library evolution, fails to launch, because the dispatch thunk no longer exists. A dynamic use fails: an `AnyObject` call returns `nil`, and `perform(_:)` raises an unrecognized-selector exception. |
| Remove `@objcDirect` from a member that stays `@objc` | Fails to launch: `Symbol not found: _-[Class sel]D`. | Works if the member stays `final`. If not, with library evolution, fails to launch, as with a removed `final`. The library exports the member's dispatch thunk instead of its native entry point. |
| Add `@objcDirect` to a `final` member that is not exposed to ObjC | Works: the member gets a direct entry point. | Works: no Swift symbol changes. |
| Remove `@objcDirect` where it was the member's only source of `@objc` | Fails to launch. A rebuild also fails, because the member leaves the generated header. | The same as for a member that stays `@objc`. |
| Remove a `public` direct member | Fails to launch: `Symbol not found: _-[Class sel]D`, also if each call has a guard. | Fails to launch, as for any removed `public` member. |
| Move a direct member to a superclass | Fails to launch: the symbol names the declaring class. | Fails to launch. Library evolution accepts the move only if the subclass keeps a redeclaration that forwards to the superclass. But a subclass cannot redeclare a direct member. |
| Give the class a new `@objc(Name)`, or change the member's selector | Fails to launch: the symbol contains the class name and the selector. | Works: no Swift symbol changes. |
| Change a direct property to `@objc dynamic`, for key-value observing | Fails to launch. | Fails to launch if the class is not `final`, because the library no longer exports the native accessors. In a `final` class, the client still calls the native getter and setter, which send no change notifications. An in-place change, such as `+=`, fails to launch. |
| Make a member with a common selector, such as `title`, direct | Also breaks ObjC source (*Source compatibility*). | No other effect. |

A Swift client of a member that an ObjC header declares calls the ObjC entry point, and gets the ObjC column's result.

A new direct member, or a changed or removed `internal` direct member that is not `@usableFromInline`, does not affect clients built against the previous version.

A Swift client needs no flag and no feature for a direct member declared in Swift, because it calls the member's native entry point.

For Swift clients, `@objcDirect` on a `public` or `@usableFromInline` member has the ABI effect of `final`, in a class with library evolution. The attribute removes the member's dispatch thunk and method descriptor, and the class's method lookup function if the member was its last vtable entry.

For Swift clients, a new `@objcDirect` breaks API, because it prevents overrides, `AnyObject` lookup, and `#selector` and `#keyPath` references. A removed `@objcDirect` does not break API for Swift clients, because the change only removes limits. For ObjC clients, an added `@objcDirect` or a new direct member breaks source with a use of the selector that Clang rejects (*Implications on adoption*). `swift-api-digester -abi` does not find most of the ABI breaks above, for Swift and ObjC clients, because it skips `@objc` declarations. A comparison of the exported symbols of the two versions finds each change that makes a client fail to launch.

## Implications on adoption

**ObjC callers of a direct member need Clang's precondition-thunk ABI** ([LLVM RFC][llvm-rfc]): the flag `-fobjc-direct-precondition-thunk` ([#170616][pr16]) and the thunk generation that it enables ([#170618][pr18]). Clang 23 is the first release that implements the ABI. No released Apple toolchain implements it now.

**Direct members need no new runtime support.** The code that Swift and Clang emit for direct members calls only runtime functions that already exist.

**The flag is a build-wide setting**, for Swift modules and for ObjC (*Linking and visibility*). Before you use `@objcDirect`:

1. Use Clang 23 or later for ObjC, and a Swift compiler whose Clang also implements the precondition-thunk ABI.
2. Build every ObjC translation unit that defines or calls a direct method with `-fobjc-direct-precondition-thunk`, also in prebuilt static libraries.
3. Pass `-enable-experimental-feature ObjCDirect` and `-Xcc -fobjc-direct-precondition-thunk` to every Swift module that writes `@objcDirect`. Pass the flag alone to every other Swift module that calls an `objc_direct` method whose definition uses the precondition-thunk ABI (*Linking and visibility*), and to every client of a binary framework whose `@inlinable` code calls such a method. For a module with the flag alone, also pass `-Wwarning ObjCDirect` to enable the `ObjCDirect` warnings (*Uses that need the ObjC runtime (2b)*). In SwiftPM, an ObjC or Swift target can pass the flag only through `unsafeFlags`. SwiftPM rejects `unsafeFlags` in a versioned dependency whose tools version is earlier than 6.2.
4. For the ObjC code of a framework, static library or SwiftPM library target, generate a second header with `-emit-clang-header-min-access internal`. Use a separate compiler run in `-emit-module` mode, with a temporary `-emit-module-path`. Import the second header in the ObjC code, not the public one. Or declare by hand, as `objc_direct` methods in a private header's category, the non-public direct members that this code calls.
5. Give each class with direct members a unique, prefixed `@objc(Name)` before its first release. A later `@objc(Name)` breaks ObjC clients (*ABI compatibility*). A later `@objc(Name)` also changes the class's runtime name, which `NSStringFromClass` returns and keyed archives store.
6. Keep each member with a common selector, such as `count`, `name` or `title`, plain (*Source compatibility*). Or give the member a new `@objc(name)` before its first release.
7. Examine what the compilers cannot diagnose, such as `respondsToSelector:` checks, string keys, SDKs that swizzle, and mocks and proxies (*Appendix: violations that the compilers cannot diagnose*).

When Clang makes the flag the default, the build-wide limit no longer applies to code built after that (*ABI compatibility*), and a module with the feature needs no explicit flag.

**`@objcDirect` follows Clang's default.** `@objcDirect` needs the experimental feature `ObjCDirect`, which release compilers accept, until Clang makes the precondition-thunk ABI its default. We intend to propose this change, preferably for LLVM 24 or 25. A change of Clang's default ABI changes no Swift source, with or without the feature, because Swift's calls to ObjC direct methods follow Clang's ABI. After this change, `@objcDirect` becomes an opt-in language feature, and later this language feature is on by default.

**`@objcDirect` is a contract** that no code uses the member dynamically. Swift rejects the uses listed under *Uses that need the ObjC runtime (2b)* in *Semantics*. In ObjC, Clang rejects these four cases:

* a direct call on an `id` or `super` receiver, or on a `Class` receiver other than `self` under ARC
* an `@selector` expression for a selector that only direct methods declare
* a subclass method that overrides a direct method
* an explicitly declared method, in the class or one of its categories, that has the same selector as a direct method

Clang does not reject a direct method whose selector matches a property accessor's. The compilers reject no other violations. *Appendix: violations that the compilers cannot diagnose* lists common violations.

**Initializers need a plan.** For a header whose class Swift code can subclass, keep the designated initializers out of `objc_direct` and `objc_direct_members`, and mark all of them `NS_DESIGNATED_INITIALIZER`. Make each direct initializer a convenience initializer that delegates through `self` to one of them. If the class has a direct designated initializer, each Swift subclass that declares a stored property or a designated initializer gets a staged warning, and Clang rejects each generated header that declares this subclass (*Initializers* in *Semantics*).

**Availability needs care.** Clang never weak-links a direct symbol, even when the method or its class is available only on an OS newer than the caller's deployment target. As a result, ObjC callers fail to load on an older OS without the symbol, even when every call is inside an `@available` check. Swift callers of a direct method declared in ObjC (`@objc @implementation` included) also fail, because Clang also emits these calls. Swift callers of a direct member declared in Swift call its native entry point, which the linker weak-links as normal.

If a client links against a library with `-weak_framework` or `-weak-l`, its references to the direct symbols of the library also become weak. But every symbol from that library then becomes weak-linked. Some libraries ship separately from their clients, such as an OS library. Until Clang emits weak references to direct symbols, the availability-gated public API of these libraries is better not direct (*Code generation in Clang* in *Future directions*). The same applies to the members of an availability-gated class.

**Direct class methods still send a message.** A caller of a direct class method first makes sure that the class is realized. Clang does this today with a message send on every call. As a result, a direct class method saves only its metadata. With many call sites, the method can cost more size than it saves. A class member that many sites call, such as a singleton accessor, is usually better plain. Direct instance members do not have this message send.

**Members with hidden entry points save the most size.** An `internal` or `package` direct member saves its metadata. An optimized link removes the direct entry point of an `internal` direct member that no ObjC code calls. If no code calls an `internal` direct member, an optimized link also removes its native entry point. A `package` or `@usableFromInline` direct member keeps its native entry point, which the module exports. The module exports a `public` direct member. In a stripped executable, only the member's export-trie entry stays. As a result, the member still saves size, but less than an `internal` member. In a dynamic library, the member's export-trie and symbol-table entries can be larger than the metadata that it saves. Also, each ObjC client that calls this member gets import entries and precondition thunks for these calls.

## Future directions

**An attribute for all members of a class.** ObjC has `objc_direct_members`, and a class-level spelling would need no attribute on each member and work with `@objcMembers`. A class-level spelling raises questions that the per-member form does not raise, and its design is better after Swift Evolution accepts the per-member semantics. The main question is how a class-level spelling works with members that cannot be direct, because most classes have such members. The first possible use is an `@objc @implementation` of a class or category that the header marks `objc_direct_members`, with no initializer in that block. The main question does not occur, because the header already makes every member in the block direct.

**Direct accessors.** The attribute could also apply to a single accessor, as an ObjC header can redeclare only the getter of a readwrite property `objc_direct`. Per-accessor directness would let an `@objc @implementation` implement such a property, which is not possible today (*`@objc @implementation`* in *Semantics*). This proposal does not include `@objcDirect` on a single accessor, because it is more work and few uses need it. Because `@objcDirect` on an accessor is an error today, a later source-compatible change can add it.

**Accessor selectors from the header.** [SE-0436][se0436] could take the selectors of accessors from the header, for plain and direct members in the same way. A stored property could then implement a header property with renamed accessors.

**Direct initializers.** A later proposal could accept `@objcDirect` on an initializer, first in a `final` class. In a `final` class, a direct initializer cannot skip a subclass's initialization, because no instance of a subclass exists. This proposal does not include this case, because it does not help `@objc @implementation`. Also, if a library removes `final` from the class later, the ABI of a `public` direct designated initializer breaks. In other classes, a direct initializer must be a convenience initializer whose `self.init` reaches an initializer that every subclass can override. Because `@objcDirect` on an initializer is an error now, these changes are source compatible. Until a later proposal adds direct initializers, a direct class method can return `self.init(…)`. ObjC callers then call the factory directly, and the call to the initializer stays dynamic, so each subclass's initialization runs.

**Initializers declared direct in ObjC categories.** The subclass check skips some direct category initializers, which can still skip a Swift subclass's initialization (*Initializers* in *Semantics*). A class that marks its designated initializers, as *Implications on adoption* recommends, does not have this problem. Swift then imports a category's direct initializer as a convenience initializer, and Clang checks that it delegates through `self`. Swift could diagnose factories that call such an initializer on a dynamic `Self`, and Clang could accept an unavailable redeclaration in a subclass's header. A run-time class check in the initializer could also forward to the normal message.

**`async` members.** The ObjC entry point of an `@objc async` method is a normal completion-handler method, and Swift already calls an imported direct completion-handler method as `async`. A direct entry point for an `@objc async` method would let `async` members be direct.

**Members of nested classes.** A nested class that the generated header prints under its own `@objc(Name)` could have direct members. Because the ObjC name is not nested, a nested declaration does not help ObjC callers, so this proposal does not include these members. The workaround is to declare the class at file scope with the same `@objc(Name)` and keep its nested spelling with a `typealias`. A later change that accepts these members is source compatible.

**Code generation in Clang.** Clang could remove two costs. The first cost is the message send that realizes the class before each call to a direct class method. With [#170619][pr19], Clang can prove that some classes are realized. Clang does not include this change yet. The second cost is the strong linking of direct calls to availability-gated methods. Clang could emit weak references to direct symbols with no change to the language.

**Visibility from the header.** In an `@objc @implementation`, Swift could take a direct entry point's visibility from the header's `visibility` attribute (*`@objc @implementation`* in *Semantics*). Clang's `@implementation` takes the visibility from the header, and the header already controls directness. This change would also include the opposite case. For a method or property that the header does not export, a `public` Swift implementation exports a symbol that Clang would hide.

**Qualifying direct symbols by module.** Swift classes with the same name in different modules get the same direct symbol (*Linking and visibility*). The generated header already gives each Swift class its module-qualified runtime name, with `SWIFT_CLASS("_TtC4LibA3Foo")`, which expands to `objc_runtime_name`. If Clang spelled a direct symbol with that runtime name, and Swift did the same, `LibA.Foo` and `LibB.Foo` would get different symbols, such as `-[_TtC4LibA3Foo bar]D`. This spelling would make direct symbols consistent with the class's own symbols, which Clang already spells that way. This spelling would change no symbol of a class declared in ObjC, unless the class uses `objc_runtime_name`. Module qualification would not help direct members in extensions of a shared class, such as `NSObject`. These members would still need prefixed selectors. The spelling should be settled before Clang makes the precondition-thunk ABI its default. If not, a later change would break the ABI of binaries built by either compiler.

**An internal generated header.** An ObjC framework declares its internal methods in a project header that only its own files import, such as a class extension in `Foo+Internal.h`. Swift could also emit an internal header that imports the public generated header and declares the module's `internal` and `package` `@objc` members in categories. Build tools could make the internal header visible only inside the module. A library's ObjC code could then call its `internal` direct members without hand-written declarations, and both headers would be safe to import. The internal header would also help plain `@objc` members, which have the same problem today. If the single public header declared `internal` members instead, clients would get API that is not public. For direct members, clients in other images would also get declarations that they cannot even link against.

**A mode that checks direct calls.** A debug-only compiler option could make each direct entry point trap on a receiver of the wrong class, so that tests find these receivers. An example is a proxy cast to the class. The same option could give each direct member a method-list entry that traps, so that tests also find dynamic uses. [SE-0160][se0160]'s `SWIFT_DEBUG_IMPLICIT_OBJC_ENTRYPOINT` also let tests find uses of inferred `@objc` entry points. The method-list entries would trap, not log and forward to the direct implementation. If the entries forwarded, dynamic uses would work in debug builds and fail only in release builds.

## Alternatives considered

**The export decision in the attribute.** Directness and visibility are independent in ObjC. The attribute could contain an export choice, so that a `public` member could be direct and not exported. We did not adopt this choice, because it would add a second control that can be different from access control. Also, `internal` already includes the recommended same-image case. A later change could control the export of a direct entry point with a visibility argument, not with an argument to `@objcDirect`. [SE-0497][se0497] lists a visibility argument for `@export` as a future direction. The case without a solution is a member that must be `public` for Swift clients, but whose ObjC symbol only its own image calls. A visibility argument could also hide the direct entry point of such a member. Of all parts of the design, we are least sure about visibility for this case.

**A `final` requirement.** The first pitch required `final` on direct members. In this proposal, a direct member cannot have an override. But `final` cannot express this rule for every direct member. In an `@objc @implementation` extension, `final` makes a member Swift-only, not an implementation of the header's declaration (*`@objc @implementation`* in *Semantics*).

**Directness from the header in `@objc @implementation`.** The compiler could make a member implementation direct when its header declaration is `objc_direct`, with no `@objcDirect` in Swift. This proposal needs `@objcDirect`, as [SE-0436][se0436] needs a member implementation to repeat each part of its header declaration that Swift can write, such as `class`. A person who reads the Swift code then sees that the member is direct.

**Other spellings.** `@objc(direct)` already means a selector named `direct`. [SE-0436][se0436] spells `@objc @implementation` as two attributes so that `@implementation` can later support other languages. But "direct" means no change for C and C++, whose functions and non-virtual members already dispatch directly. An `@direct` attribute or a `direct` modifier would read as a Swift dispatch control, which `final` already is. A reuse of `final` would change the ObjC ABI of every current `@objc final` member. Like `@objcMembers`, `@objcDirect` names an ObjC-specific variant of `@objc`.

**A name argument.** The attribute could take the member's ObjC name, as in `@objcDirect(renamedSelector)`. We did not adopt a name argument, because a member could then have two names, as in `@objc(first) @objcDirect(second)`, which the compiler would need to diagnose. Instead, a direct member takes its ObjC name from `@objc(name)`, as in `@objc(renamedSelector) @objcDirect`. [SE-0436][se0436] also keeps a category's name on `@objc`, as in `@objc(CategoryName) @implementation`. A later name argument is source compatible.

**Key-value coding through instance variables.** Swift could keep the type encoding of a direct property's instance variable, so that key-value coding works through it, as in ObjC. For a Swift class, this access is not safe (*Uses that need the ObjC runtime (2b)*).

**Calls through the precondition thunk in the module that implements the class.** The module that implements an `@objc @implementation` class could call the class's direct members through Clang's precondition thunk, as other modules do. Instead, this module calls the native entry point, because optimization cannot remove three costs of the thunk route. Swift's optimizer has only an external declaration. The thunk route changes a `String` result to `NSString` and back. The thunk's `nil` check stays, even for a receiver that is not optional.

**A dispatch thunk for resilience.** The compiler could keep a dispatch thunk and a method descriptor for a direct member, so that an added `@objcDirect` would not break Swift clients. This idea applies to a `public` member that is not `final` for another reason, in a class built with library evolution. The kept thunk and descriptor would cost part of the size that `@objcDirect` saves, and show a vtable entry that no subclass can override. An added `@objcDirect` on a plain `@objc` member already breaks the member's ObjC clients (*ABI compatibility*). As a result, the kept thunk would not make this change compatible. Instead, an added `@objcDirect` breaks the ABI, as an added `final` does.

**An ABI choice per declaration.** Clang selects the direct-method ABI per translation unit, so every ObjC translation unit that calls a direct member needs `-fobjc-direct-precondition-thunk`. The generated header could instead give each direct member a marker for the precondition-thunk ABI, for example an argument to `objc_direct`. A caller whose Clang can read the marker would then select the correct ABI without the flag, and builds that use both ABIs would link. This proposal does not adopt a marker, because a marker needs a new Clang attribute and ABI rule. Also, the change of Clang's default to the precondition-thunk ABI would remove the flag for code built after that.

**A second entry point with the default ABI.** Swift could also emit each direct member under the hidden default-ABI symbol `\01-[Class sel]`, which does the `nil` check and the class realization, and then calls `-[Class sel]D`. ObjC code in the same image could then call the member without the flag, also with a Clang that does not implement the precondition-thunk ABI. This proposal does not add a second entry point, because a mismatch of ABIs is only a problem of adoption, and the change of Clang's default ends it for code built after that. A direct member has one direct symbol, so a caller with the other ABI fails to link. Swift calls to direct methods declared in ObjC have the same rule: a Swift caller and an ObjC definition with different ABIs fail to link. In both directions, use the flag in each ObjC translation unit and Swift module (*Implications on adoption*), or wait for a Clang that has the precondition-thunk ABI as its default.

**More compile-time checks.** The compiler could diagnose more incorrect code. Each of these problems is not common, or causes a clear failure later:

* a `self.init` delegation in a module without the flag. A caller and a definition with different ABIs fail to link.
* a direct member that is newer than the deployment target, in a library that ships separately. A client can fail to launch on an older OS, until Clang weak-links direct symbols (*Code generation in Clang* in *Future directions*).
* a direct member with the selector of another declaration. Under ARC, Clang rejects a message with this selector to an `id` receiver. A client can prevent this Clang error with a receiver whose type is a class, not `id`. But a client cannot call a hidden direct symbol at all, so a hidden Swift implementation gets a warning (*`@objc @implementation`* in *Semantics*).
* `@objc` protocol witnesses and replacements of a plain header property or subscript with one direct accessor (*`@objc @implementation`* in *Semantics*).
* a plain property or subscript with the selector of a direct method in a header. The compiler can miss this problem. This problem is not common.

## Appendix: link errors

A direct symbol can cause these link errors:

| Linker error | Where | Cause |
|---|---|---|
| undefined symbol `-[Class sel]`, without `D` | referenced from an ObjC object file | That translation unit did not use the flag. |
| undefined symbol `-[Class sel]`, without `D` | referenced from a Swift object file | That module did not use the flag. Or the ObjC definition is in another image, where the default ABI hides it. |
| undefined symbol `_-[Class sel]D` | referenced from any object file | The ObjC translation unit with the definition did not use the flag. Or the module does not export the member, and the caller is in another image (*Linking and visibility*). Clang exports a member declared in ObjC only if its declaration has `visibility("default")`. Clang exports an accessor declared in ObjC only if Clang synthesizes it, or if its hand-written definition repeats the attribute. |
| duplicate symbol `_-[Class sel]D` | defined in two object files | Two direct members with the same printed class name and selector, in same-named classes or in extensions of one class (*Linking and visibility*). |

## Appendix: violations that the compilers cannot diagnose

The compilers cannot diagnose these violations of the `@objcDirect` contract (*Implications on adoption*), among others:

| Violation | Result |
|---|---|
| `respondsToSelector:`, `class_getInstanceMethod`, `class_copyMethodList` or `class_copyPropertyList` | Finds no member, with no error. A feature check takes its other branch, and reflection skips the member. |
| A method that a framework finds by name, such as an XCTest `test…` method or `+keyPathsForValuesAffecting<Key>` | Never found, with no error. The test never runs, and the framework uses its default. |
| A method added with `class_addMethod` or `class_replaceMethod`, as by an SDK that swizzles | Found only by message sends, so direct calls skip the added method and the SDK's instrumentation. |
| A key-value observer registered with a string key path | Gets no automatic change notifications. For a direct property implemented in Swift, a registration with `.initial` and `.new` together raises. |
| A partial mock or a zombie (`NSZombieEnabled`), whose class changes at run time | Direct calls do not go through the new class. The stub never runs. A direct call on a zombie runs on the deallocated object without a report. Only an unoptimized Swift implementation reports the zombie, because its entry point retains `self`. |
| A selector from a string, as in `NSSelectorFromString` or `perform(_:)`, or in a nib or storyboard action | Fails at run time: a message finds no method. |
| A hand-written declaration of a direct member without `objc_direct`, such as a category in a private header | Fails at run time: a message finds no method. |
| For a direct property implemented in Swift: a string key, as in `value(forKey:)`, `NSPredicate(format:)`, `NSSortDescriptor(key:ascending:)` or a binding. Or a key path in a variable or passed to an unchecked API, such as `SortDescriptor`. | Fails at run time: key-value coding raises, or the key path's conversion to a string traps. |
| An `AnyObject` call or a message to an `id<Protocol>` receiver that finds another declaration of the selector. Without ARC, such a message to `id`, which Clang only warns about. | An unrecognized-selector exception on an instance that has only the direct member, or `nil` from an optional-chained call such as `o.lookup?()`. |
| A wrong-class receiver, typed as the member's class. Examples are proxies cast to the class, such as AppKit's `-animator` and UIKit's `+appearance` proxies, the object from `NSUndoManager`'s `prepareWithInvocationTarget:`, and `NSProxy` mocks. Also, a wrong object in an unchecked collection, such as an `NSArray<Item *>`. In Swift, also a proxy for a class declared in ObjC, which passes an `as?` cast. | Undefined behavior (*Receivers of the wrong class (2c)* in *Semantics*). Usually, the call reads incorrect data, writes into the proxy, or crashes. |

[se0160]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0160-objc-inference.md
[se0436]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0436-objc-implementation.md
[se0436-future]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0436-objc-implementation.md#extending-objc-capabilities-to-extend-objc-implementation-capabilities
[se0495]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0495-cdecl.md
[se0497]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0497-definition-visibility.md
[pr18]: https://github.com/llvm/llvm-project/pull/170618
[pr19]: https://github.com/llvm/llvm-project/pull/170619
