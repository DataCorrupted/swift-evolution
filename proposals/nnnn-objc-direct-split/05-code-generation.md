### Code generation

**An `@objcDirect` method (including accessors and subscripts) reuses the `@objc` bridging thunk that Swift already emits as a foreign entry point.** For a direct member, only the `@objc` thunk's symbol and signature change: the thunk is emitted under the direct name, without `_cmd`, and is left out of the class's ObjC metadata. `@objcDirect` adds no new lowering and no entry point beyond the `@objc` thunk. Swift callers of a direct member of a class declared in Swift keep calling the native Swift entry point, statically, including through `super` and from a protocol witness. Swift callers in the module that implements an `@objc @implementation` class call the native entry point too; other modules call the member's direct entry point (see *`@objc @implementation`* in *Semantics*).

**A direct member's symbol is `-[Class selector]D` for an instance member and `+[Class selector]D` for a class member**, as implemented in `-fobjc-direct-precondition-thunk`. `Class` is the printed `@interface` name (for a class declared in Swift, its `@objc(Name)` if it has one, otherwise its Swift name). The generated header still attachs the mangled runtime name to the class, with `SWIFT_CLASS("_TtC…")`, which expands to `objc_runtime_name`, and Clang uses that name for class references, but not for direct symbols; *Linking and visibility* will explain more about what that means for name collisions. A method-level `@objc(name)` renames the selector in the symbol; a `throws` member takes the usual trailing `NSError **`:

```llvm
define void @"-[PlainClass renamedSelector]D"(ptr %0)                  ; @objc(renamedSelector)
define void @"-[CustomName ping]D"(ptr %0)                              ; @objc(CustomName) class
define ptr  @"-[Throwing throwableWithCond:error:]D"(ptr %0, i64 %1, ptr %2)
```

**A direct member declared in an extension gets the same kind of symbol, with no category name**, as in Clang's spelling. The generated header declares the member in the extension's category, and an extension whose `@objc` members are all direct registers no category at run time; an `@objc @implementation` category whose members are all direct is left out the same way, unless the header gives it protocols to register, as Clang does.

**The generated header marks direct members with macros that its preamble guards on `__has_attribute(objc_direct)`:**

```objc
#if !defined(SWIFT_OBJC_DIRECT)
# if __has_attribute(objc_direct)
#  define SWIFT_OBJC_DIRECT __attribute__((objc_direct))
# else
#  define SWIFT_OBJC_DIRECT
# endif
#endif
#if !defined(SWIFT_OBJC_DIRECT_PROPERTY)
# if __has_attribute(objc_direct)
#  define SWIFT_OBJC_DIRECT_PROPERTY direct
# else
#  define SWIFT_OBJC_DIRECT_PROPERTY
# endif
#endif
```

**Enabling the feature also turns on `-fobjc-direct-precondition-thunk` in the Swift compiler's own Clang instance, so the direct symbols Swift defines match the ones Clang callers reference.** The same option also governs calls from Swift to a member declared `objc_direct` in ObjC, which follow Clang's direct-method ABI rather than this proposal (see *Linking and visibility*).

**An ObjC caller of a direct member keeps a message send's semantics, apart from dispatch.** A direct call on a `nil` receiver still returns zero, struct results included, without writing out-parameters or calling block arguments, and the call evaluates its arguments once whether or not the receiver is `nil`. Clang omits the `nil` check only where it can prove the receiver isn't `nil`, such as `self` in an ARC method or a class receiver that isn't weak-linked; it doesn't trust `_Nonnull`. Clang's precondition thunk realizes the class before a class method runs, so `+initialize` still runs first. A direct entry point's ownership conventions follow the `@objc` thunk, so methods in the `alloc`, `new`, `copy`, `mutableCopy` and `init` families keep their conventions, and the `@objc` thunk's Swift 6 isolation check stays.
