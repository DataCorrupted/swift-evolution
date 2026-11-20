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
