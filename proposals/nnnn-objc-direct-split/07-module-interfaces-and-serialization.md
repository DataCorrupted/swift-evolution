### Module interfaces and serialization

**The compiler serializes `@objcDirect` in binary modules and prints it in textual interfaces.** While the feature is experimental, a module interface records the feature in its `swift-module-flags`, so that the interface rebuilds without other options. `$ObjCDirect` guards the declarations that use `@objcDirect`, as for other experimental features. The compiler prints each direct method, property or subscript with the implicit `final` that prevents overrides (2a). The example class is not `final`:

```swift
// swift-module-flags: -target arm64-apple-macosx14.0 -enable-objc-interop -enable-library-evolution -language-mode 5 -enable-experimental-feature ObjCDirect -module-name Mod
@_inheritsConvenienceInitializers @objc public class Cache : ObjectiveC::NSObject {
  #if compiler(>=5.3) && $ObjCDirect
  @objc @objcDirect final public func lookup(_ key: Swift::String) -> ObjectiveC::NSObject?
  #endif
  …
}
```

**A compiler without `$ObjCDirect` skips the guarded declarations.** Clients of this compiler find no direct members, and a use of one fails to type-check. For example, the error contains "has no member" or, for an initializer, "cannot be constructed because it has no accessible initializers". If an `@inlinable` body calls a direct member and has no guard, a compiler without `$ObjCDirect` fails to build the interface.

**A module interface does not record `-fobjc-direct-precondition-thunk`, because each client's own flag controls the ABI of its inlined calls to direct members declared in ObjC** (*Implications on adoption*). These calls include `self.init` delegations.
