### Code generation

**A direct member uses the `@objc` thunk that Swift already emits as its ObjC entry point.** Only the thunk's symbol, signature and linkage change. Swift emits the thunk under the direct name, without `_cmd`, with the visibility of *Linking and visibility*, and outside the class's runtime metadata.

**Swift calls the native entry point of a direct member of a class declared in Swift statically, also through `super` and from a protocol witness.**

**In the module that implements an `@objc @implementation` class, Swift calls a direct member's native entry point.** As [SE-0436][se0436] specifies, other members call each other through `objc_msgSend`, but a direct member has no dynamic dispatch to keep. Calls to a direct member of an `@objc @implementation` class use Clang's precondition thunk instead in these cases:

- calls from another module or from inlinable code
- calls when the member's Swift signature is different from the header's
- `await` calls to the imported `async` form of a direct completion-handler method

**A direct member's symbol is `-[Class sel]D` for an instance member and `+[Class sel]D` for a class member**, as in `-fobjc-direct-precondition-thunk`. `Class` is the printed `@interface` name, not the module-qualified runtime name that `SWIFT_CLASS("_TtC…")` gives the class (*Linking and visibility*). For a class declared in Swift, the printed name is its `@objc(Name)` or, without one, its Swift name. For a renamed selector, a renamed class and a `throws` method:

```llvm
define void @"-[PlainClass renamedSelector]D"(ptr %0)                  ; @objc(renamedSelector)
define void @"-[CustomName ping]D"(ptr %0)                              ; @objc(CustomName) class
define ptr  @"-[Throwing throwableWithCond:error:]D"(ptr %0, i64 %1, ptr %2)
```

**Each accessor's symbol uses its own selector**, as in `-[Cache isFull]D` for `@objcDirect var full: Bool { @objc(isFull) get { … } }`. A class property's accessors are class methods, such as `+[Cache defaultCapacity]D`.

**A direct member declared in an extension gets the same kind of symbol, with no category name**, as in Clang. The generated header declares the member in the extension's category. As in Clang, an extension or `@objc @implementation` category with only direct `@objc` members and no `@objc` protocols registers no category at run time.

**The generated header marks each direct method and initializer with the macro `SWIFT_OBJC_DIRECT` and each direct property with `SWIFT_OBJC_DIRECT_PROPERTY`.** The header's preamble defines the two macros as `__attribute__((objc_direct))` and `direct` where Clang supports `objc_direct`. In other places, the macros are empty. There, an ObjC call to a direct member compiles to a message send that finds no method at run time. Where Clang supports `objc_direct` but compiles a translation unit without `-fobjc-direct-precondition-thunk`, that translation unit references `-[Class sel]`, not `-[Class sel]D`. The link then fails (*Appendix: link errors*). `SWIFT_OBJC_DIRECT_PROPERTY` is last in the attribute list, where an empty expansion still parses. For a property, a class property and a subscript:

```objc
@property (nonatomic, readonly, SWIFT_OBJC_DIRECT_PROPERTY) NSInteger hits;
SWIFT_CLASS_PROPERTY(@property (nonatomic, class, readonly, SWIFT_OBJC_DIRECT_PROPERTY) NSInteger defaultCapacity;)
+ (NSInteger)defaultCapacity SWIFT_WARN_UNUSED_RESULT SWIFT_OBJC_DIRECT;
- (NSObject * _Nullable)objectForKeyedSubscript:(NSString * _Nonnull)key SWIFT_WARN_UNUSED_RESULT SWIFT_OBJC_DIRECT;
```

**Because the feature enables `-fobjc-direct-precondition-thunk` in the Swift compiler's own Clang instance, the direct symbols that Swift defines match the symbols that Clang callers reference.** The flag also controls calls from Swift to members declared `objc_direct` in ObjC, which follow Clang's direct-method ABI (*Linking and visibility*).

**An ObjC caller of a direct member keeps a message send's semantics, except for dispatch.** A direct call on a `nil` receiver evaluates its arguments one time and returns zero, struct results included. The call does not write out-parameters or call block arguments. The caller's precondition thunk, `-[Class sel]D_thunk`, returns zero for a `nil` receiver. If not, it calls `-[Class sel]D` with the same arguments. For a class method, the thunk first makes sure that the class is realized and initialized. Clang calls `-[Class sel]D` without the thunk only for an instance method whose receiver it can prove is not `nil`. An example is `self` in an ARC method outside the `init` family. A call on a `_Nonnull` receiver still uses the thunk. As a result, the direct entry point does not need to check its receiver for `nil`, or a class method's class for realization and initialization. Direct methods in the `alloc`, `new`, `copy`, `mutableCopy` and `init` families keep their ownership conventions, and the `@objc` thunk's Swift 6 isolation check stays.
