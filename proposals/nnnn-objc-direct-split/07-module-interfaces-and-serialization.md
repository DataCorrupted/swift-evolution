### Module interfaces and serialization

**The compiler serializes `@objcDirect` in binary modules and prints it in textual interfaces.** While the feature is experimental, a module interface records the feature in its `swift-module-flags`, so that the interface rebuilds without other options. The compiler prints each direct method, property or subscript with the implicit `final` that prevents overrides (2a). `$ObjCDirect` guards each declaration that uses `@objcDirect`. In the `#else` branch, the interface repeats the declaration with `@nonobjc final` in place of `@objc @objcDirect`. Interfaces use the same mechanism for `@c`, with `@_cdecl` in the `#else` copy. The example class is not `final`:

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

**A module interface does not record `-fobjc-direct-precondition-thunk`, because each client's own flag controls its inlined calls to ObjC direct methods** (*Linking and visibility*).
