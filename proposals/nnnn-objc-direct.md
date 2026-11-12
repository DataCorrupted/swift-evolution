# Direct dispatch for members of ObjC-exposed classes

* Proposal: [SE-NNNN](nnnn-objc-direct.md)
* Authors: [Peter Rong](https://github.com/DataCorrupted), [Sharon Xu](https://github.com/sharonxu)
* Review Manager: TBD
* Status: **Awaiting review**
* Implementation: [swiftlang/swift#91894](https://github.com/swiftlang/swift/pull/91894).
* Experimental Feature Flag: `ObjCDirect`
* Review: ([first pitch](https://forums.swift.org/t/pitch-introduce-objc-direct-attribute/65138)) ([second pitch](https://forums.swift.org/t/pitch-2-objcdirect-direct-dispatch-for-objective-c-exposed-methods/89708))

## Summary of changes

Adds `@objcDirect` for methods, initializers, properties and subscripts of ObjC-exposed classes. ObjC calls them like `objc_direct` members, with no selector or method- or property-list entry. `@objc @implementation` can implement `objc_direct` members a header declares, the compiler diagnoses misuse it can see, and non-public direct members usually shrink the binary.

## Motivation

In Swift, marking a member `@objc` always produces the same things: an entry in the class's method or property list, a selector, and dynamic dispatch through `objc_msgSend` at every ObjC call site. **There is no good way to say that a member should be callable from ObjC using static dispatch.**

ObjC, on the other hand, has allowed developers to choose direct dispatch since 2019. With `__attribute__((objc_direct))` or `@property (direct)`, Clang emits no ObjC metadata for the member and turns each call into a plain C call. This disparity between the languages leaves Swift's interoperability incomplete, hurts ergonomics for developers, and makes the binary carry metadata that nothing looks up.

### Cross-language completeness

**Today, Swift can neither define a direct method nor diagnose code that misuses one.** Swift can call an `objc_direct` method declared in a header, but it never emits one, so every ObjC call to a Swift method is dynamically dispatched. This limitation also blocks `@objc @implementation`: the "Future directions" of [SE-0436][se0436-future] list `objc_direct` methods and `direct` properties among the members it cannot implement, so a header-first class that declares them cannot be implemented in Swift.

Furthermore, **code that misuses a direct method compiles and fails only at run time**. Without this proposal, for example, an imported `objc_direct` method can witness a required `@objc` protocol requirement: the conformance compiles, and every call through the protocol fails with an unrecognized selector, or silently runs a superclass's method with the same selector. With `@objcDirect` enabled, the compiler reports any misuse it can see at build time. *Detailed design* lists what it rejects, and *Implications on adoption* lists the cases it cannot catch.

### Ergonomics

Even what developers can do today comes with an overhead. For starters, **migration is penalized: a `direct` ObjC method rewritten in a Swift class silently reverts to message dispatch.** This restores the metadata that the ObjC version was deliberately written to avoid. A rewrite that ought to preserve behavior becomes a size regression, and the developer can do little to prevent it: even keeping the header and implementing the class with `@objc @implementation` doesn't work.

**The alternative is hand-written thunks.** A developer can get a direct call from ObjC into Swift only by using `@c` (formerly `@_cdecl`; [SE-0495][se0495]) to expose a free function with a C entry point. However, that function lives outside the method's class, adding maintaince pressure and losing the bridging that the `@objc` thunk would have provided for free.

### Optimization

`@objc` settles exposure and dispatch at once, so a member called only by ObjC code in the same image still pays for runtime metadata that nothing ever looks up. **A direct member has no method-list or property-list entry, no method type encoding, and no selector reference.** A `public` direct member is still exported, and in a stripped build its export entries outweigh the metadata it saves, so it is there for completeness, not size. Hidden members are where the savings are (see *Implications on adoption*): if nothing calls an `internal` direct member, an optimized build linked with `-dead_strip` removes its code too.

## Background: the direct-method ABI

The 2026 rework of Clang's direct-method ABI removed the obstacle that stalled the 2023 pitch: the caller now owns the preconditions, so Swift only has to emit the callee.

**2019 — `objc_direct` lands in Clang 10.** `__attribute__((objc_direct))` and `objc_direct_members` removed a method's ObjC metadata and turned its call sites into plain C calls. To stay compatible with `objc_msgSend` semantics, the *callee* did three things: it nil-checked `self`, it realized the class first (`[self self]`) if it was a class method, and it kept `_cmd` in its signature, with the caller leaving it undefined. Clang 16 removed `_cmd` from the signature; the callee still does the other two unless the precondition-thunk ABI is enabled. Every direct method also had enforced hidden visibility, so nothing outside the image could bind to it. And because the callee made the checks, another compiler could implement one only by repeating them.

**2023 — the [first pitch][pitch1] for `@objcDirect`.** It stalled on the callee-side design: with the `nil` check inside the callee, SILGen would have had to emit that check on `self` before ObjC could call the Swift implementation.

**2026 — the ABI is reworked and shipped in Clang 23.** The preconditions moved from the callee into a thunk emitted by each caller ([LLVM RFC][llvm-rfc]):

| | Default ABI | Precondition-thunk ABI (Clang 23, opt-in) |
|---|---|---|
| Symbol | `\01-[Class sel]`, enforced hidden | `-[Class sel]D`, hidden unless the declaration has a visibility attribute |
| `nil` check | in the callee, unconditionally | in the caller's `-[Class sel]D_thunk`, only where the receiver may be `nil` |
| Class realization | in the callee, unconditionally | in the same thunk |

The precondition thunk is `linkonce_odr` and hidden; each translation unit that needs one emits an identical copy, and the linker folds them. In Clang 23, the precondition-thunk ABI is opt-in through the [`-fobjc-direct-precondition-thunk`][pr16] flag.

With precondition thunks, a direct method's implementation now has an agreed ABI: the symbol `-[Class sel]D`, which a Clang caller in another translation unit can reference. The [RFC][llvm-rfc] and PRs [#170616][pr16] and [#170618][pr18] specify this ABI. The precondition thunk for a Swift direct member is also emitted by clang since the caller is always on the ObjC side. Swift only has to emit the callee: the `@objc` thunk under that ABI and the bare implementation.

[pitch1]: https://forums.swift.org/t/pitch-introduce-objc-direct-attribute/65138
[llvm-rfc]: https://discourse.llvm.org/t/rfc-optimizing-code-size-of-objc-direct-by-exposing-function-symbols-and-moving-nil-checks-to-thunks/88866
[pr16]: https://github.com/llvm/llvm-project/pull/170616

## Proposed solution

Add an attribute, `@objcDirect`, that can be written on a method, initializer, property or subscript of a class exposed to ObjC:

```swift
@objc public final class Cache: NSObject {
  @objcDirect var capacity: Int

  @objcDirect init(capacity: Int) { … }

  @objcDirect subscript(index: Int) -> NSObject? { … }

  @objcDirect func lookup(_ key: String) -> NSObject? { … }
  @objc       func refresh() { … }
}
```

Semantically, `@objcDirect` implies the following rules (see [*Semantics*](#semantics)):

1. **`@objcDirect` implies `@objc`.** Writing it on a member that is not already exposed adds the exposure, and the ordinary `@objc` checks apply.
2. **`@objcDirect` implies static dispatch.** Every call, from Swift or ObjC, is bound at compile time to the member's one implementation, so nothing chooses one at run time:
   - **(a) No override.** An override runs only through dynamic dispatch, and a direct member has neither a vtable entry nor a method-list entry. So nothing can override a direct member, in any module, and it can't override anything.
   - **(b) No runtime lookup.** With no selector reference, method-list entry or property-list entry, nothing that goes through the ObjC runtime can reach a direct member: `#selector`, `#keyPath`, key-value coding and observing, `AnyObject` lookup, `@objc` protocol conformance, `perform(_:)`, `respondsToSelector:`, swizzling, runtime introspection. The compiler rejects the uses it can see when the feature is on; the rest fail at run time or quietly behave as if the member were absent.
   - **(c) No forwarding.** A direct call runs the member's implementation on whatever receiver it is given, so a call on a receiver of the wrong class, such as a proxy, is undefined behavior.

This means the generated header declares the direct members as direct:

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

ObjC calls compile to static calls, and the Swift module defines one symbol per direct entry point, none of which takes `_cmd` (see [*Code generation*](#code-generation)):

```llvm
define hidden i64  @"-[Cache capacity]D"(ptr %0)
define hidden void @"-[Cache setCapacity:]D"(ptr %0, i64 %1)

define hidden ptr  @"-[Cache initWithCapacity:]D"(ptr %0, i64 %1)

define hidden ptr  @"-[Cache objectAtIndexedSubscript:]D"(ptr %0, i64 %1)

define hidden ptr  @"-[Cache lookup:]D"(ptr %0, ptr %1)
```

For comparison, `refresh` is a normal `@objc` method and it keeps its selector, method-list entry, and `objc_msgSend` call sites. `capacity` has no property-list entry either:

```llvm
; Swift module: refresh, and the trapping stub for the uninherited init()
@_INSTANCE_METHODS__TtC3App5Cache = internal constant { i32 24, i32 2, [
    { @"\01L_selector_data(refresh)", @".str.7.v16@0:8", @"$s3App5CacheC7refreshyyFTo" },
    { @"\01L_selector_data(init)",    @".str.7.@16@0:8", @"$s3App5CacheCACycfcTo" }] }
@_DATA__TtC3App5Cache = internal constant { …, ptr null }   ; no property list

; ObjC caller, at -O0
call void @"objc_msgSend$refresh"(ptr %0, ptr undef)   ; [cache refresh]
call ptr  @"-[Cache lookup:]D_thunk"(ptr %1, ptr %2)   ; [cache lookup:key]
```

A direct entry point is called by name, and has an external symbol, exported only for a `public` member. `Cache`'s direct members are `internal`, so their symbols are hidden: ObjC code in the same image can call them, but code in another image can't link against them. The symbol isn't qualified by its module, so classes with direct members need unique ObjC names. The ObjC callers must be compiled with `-fobjc-direct-precondition-thunk` to call them (see [*Linking and visibility*](#linking-and-visibility)).

A module interface prints a direct member with `@objcDirect`. While `ObjCDirect` is experimental, the interface also enables it in its flags, so a client sees the attribute whether or not it enables the feature itself, and guards the declarations that use it with `$ObjCDirect`. A client without the feature still can't override a direct member, but the uses that rule 2b rejects get only off-by-default warnings there (see [*Module interfaces and serialization*](#module-interfaces-and-serialization)).

## Detailed design

### Semantics

This section expands the rules sketched in *Proposed solution* and cites them as (1), (2a), (2b) and (2c).

#### Exposure to ObjC (1)

**`@objcDirect` implies `@objc`, so writing it exposes the member to ObjC and the ordinary `@objc` checks apply.** This section covers direct members that the generated header prints. For a member that an ObjC header declares and `@objc @implementation` implements, see *`@objc @implementation`*.

**A direct member can be a method (instance or class method), initializer, property or subscript, in a class or an extension of one.** The class must be exposed to ObjC and declared at file scope or in ObjC. This excludes:

* global functions, and members of a struct, enum or protocol;
* members of a class that is not exposed to ObjC — a generic class, a class with generic ancestry, or a Swift class that does not derive from an ObjC one;
* members of a local class, which no header prints;
* members of a nested class declared in Swift: allowing nesting gains ObjC callers nothing, so this proposal defers this case (see *Future directions*);
* `async` members, which are not supported yet (see *Future directions*);
* `private` and `fileprivate` members, and members of such classes, since no generated header prints anything less than the whole module can see.

**On a property or subscript, `@objcDirect` makes each accessor a direct entry point.** It can't be written on a single accessor, because `@objcDirect`, like `@objc`, applies to a property as a whole: an `@objc` property can't expose one accessor without the other, and `@objc(name)` on an accessor only renames that accessor's selector. Direct accessors would go beyond that model (see *Direct accessors* in *Future directions*). Each accessor's symbol is spelled from its own selector, as in `-[Cache setCapacity:]D`, or `-[Cache isFull]D` for `@objcDirect var full: Bool { @objc(isFull) get { … } }`, where `@objc(isFull)` renames the getter's selector; a class property's accessors are class methods, such as `+[Cache shared]D`. An accessor with narrower access gets the narrower visibility: the setter of a `public private(set) var` is hidden and never printed, so ObjC sees the property as `readonly`, and an `internal(set)` setter appears only in a header that includes internal declarations. `willSet` and `didSet` run when ObjC calls a direct setter.

**In the generated header, a direct property is marked with a macro `SWIFT_OBJC_DIRECT_PROPERTY`, and a class property's and a subscript's accessors are declared as methods marked `SWIFT_OBJC_DIRECT`.** `SWIFT_OBJC_DIRECT_PROPERTY` expands to `direct` where Clang supports it and comes last in the attribute list, where an empty expansion still parses. For a read-only property `hits`, a class property `shared` and a read-only subscript keyed by `String`:

```objc
@property (nonatomic, readonly, SWIFT_OBJC_DIRECT_PROPERTY) NSInteger hits;
SWIFT_CLASS_PROPERTY(@property (nonatomic, class, readonly, strong, SWIFT_OBJC_DIRECT_PROPERTY) Cache * _Nonnull shared;)
+ (Cache * _Nonnull)shared SWIFT_WARN_UNUSED_RESULT SWIFT_OBJC_DIRECT;
- (NSObject * _Nullable)objectForKeyedSubscript:(NSString * _Nonnull)key SWIFT_WARN_UNUSED_RESULT SWIFT_OBJC_DIRECT;
```

**A subscript must take exactly one index, the only kind ObjC can express.**

#### Overriding (2a)

**Nothing can override a direct member, and a direct member can't override anything.** Every call to a direct member, from Swift or ObjC, is bound at compile time to its one implementation, so an override of it would never run: a call on a subclass instance would still run the superclass's implementation. In the other direction, callers of an overridden member dispatch dynamically, and a direct member has no vtable or method-list entry for that dispatch to find. The implementation enforces the rule by making a direct method, property or subscript implicitly `final`, which reuses the existing checks and matches how Swift treats `static` and imported `objc_direct`, both of which are implicitly `final`. Both are errors in every module, including a client without the feature:

```swift
class Base: NSObject {
  init(value: Int) { super.init() }
  @objcDirect func greet() {}
  // note: instance method 'greet()' is implicitly 'final' because of '@objcDirect'
  @objcDirect convenience init(twice: Int) { self.init(value: twice * 2) }
  // note: overridden declaration is here
}
class Sub: Base {
  override func greet() {}
  // error: instance method overrides a 'final' instance method
  init(twice: Int) { super.init(value: twice) }
  // error: initializer overrides an '@objcDirect' initializer [#ObjCDirect]
}
```

**A `deinit` can't be direct**, because it implements `-dealloc`, which always overrides the superclass's.

**A direct member can't be `open`**, which promises that subclasses in other modules can override it; write `public` instead. An initializer can't be `final`, so the override check reads `@objcDirect` for it instead. A member of an `@objc @implementation` extension follows the header's `objc_direct` declaration, which already can't be overridden (see *`@objc @implementation`*).

**A subclass can't redeclare a direct convenience initializer**, although Swift normally lets a subclass redeclare a superclass's convenience initializer without `override`. The redeclaration would have the same selector, and Clang forbids redeclaring a direct method in a subclass's `@interface`, so the subclass's generated header wouldn't compile, and ObjC calls to that selector would run the superclass's initializer anyway. In the example above, `Sub`'s `init(twice:)` is rejected for this reason.

**A direct member cannot reuse a selector that its class or a superclass already declares, even if the existing declaration is in an extension or an ObjC category.** A direct member that reuses a selector of its own class would redeclare the member that already has that selector, which the ordinary `@objc` checks reject (1). A direct member that reuses a superclass's selector would override the superclass's member under another Swift name, and a direct member can't override another member. The compiler rejects a reused selector whenever it sees the existing declaration, including in an extension of a class declared in ObjC or in another module:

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

**A direct member cannot take the selector of a requirement of an `@objc` protocol that its class adopts either.** A call through the protocol is a message send, which can't reach a direct member (see *Uses that need the ObjC runtime (2b)*).

**The Swift compiler can reject a reused selector only if it sees the existing declaration, and so can Clang in ObjC.** A selector declared where the Swift module can't see it, such as in a category inside an ObjC implementation file, can therefore be reused unnoticed, with the same result as reusing it from an `objc_direct` method declared in ObjC: code that imports the generated header calls the direct member, and a message send reaches the existing method.

<!-- split: nnnn-objc-direct-split/01-uses-that-need-the-objc-runtime-2b.md -->

<!-- split: nnnn-objc-direct-split/02-initializers.md -->

<!-- split: nnnn-objc-direct-split/03-objc-implementation.md -->

<!-- split: nnnn-objc-direct-split/04-members-imported-from-objc.md -->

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

[se0436]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0436-objc-implementation.md
[se0436-future]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0436-objc-implementation.md#extending-objc-capabilities-to-extend-objc-implementation-capabilities
[se0495]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0495-cdecl.md
[pr18]: https://github.com/llvm/llvm-project/pull/170618
[pr19]: https://github.com/llvm/llvm-project/pull/170619
