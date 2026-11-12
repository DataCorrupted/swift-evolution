### Module interfaces and serialization

**`@objcDirect` is serialized in binary modules and printed in textual interfaces.** While the feature is experimental, a module interface records the feature in its `swift-module-flags`, so the interface rebuilds without extra options. Declarations that use the attribute are guarded by `$ObjCDirect`, as for other experimental features. A direct method, property or subscript is printed with the implicit `final` that enforces (2a), here in a class that is not itself `final`:

```swift
// swift-module-flags: -target arm64-apple-macosx14.0 -enable-objc-interop -enable-library-evolution -language-mode 5 -enable-experimental-feature ObjCDirect -module-name Mod
@_inheritsConvenienceInitializers @objc public class Cache : ObjectiveC::NSObject {
  #if compiler(>=5.3) && $ObjCDirect
  @objc @objcDirect final public func lookup(_ key: Swift::String) -> ObjectiveC::NSObject?
  #endif
  …
}
```

**A compiler that lacks `$ObjCDirect` skips the guarded declarations, so its clients see no direct members, and a use of one reports that the type "has no member".** An `@inlinable` body that isn't itself guarded but calls a direct member makes the interface fail to build with a compiler that lacks `$ObjCDirect`.

**The interface doesn't record the Clang option `-fobjc-direct-precondition-thunk`, because enabling the feature implies it.** Dropping `@objcDirect` from interfaces would also make them rebuildable, but a header generated from a module rebuilt that way would lose `SWIFT_OBJC_DIRECT`, and ObjC callers would message a selector the member does not have.
