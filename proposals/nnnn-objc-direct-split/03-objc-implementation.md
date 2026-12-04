#### `@objc @implementation`

**In an `@objc @implementation` extension, a direct member must match the header, because every caller compiles against it.** A member implementation is `@objcDirect` if, and only if, its header declaration is `objc_direct`. If not, the header's callers and the Swift implementation use different ABIs for the member. As a result, a direct call fails to link, or a message send finds no method:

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

**Renamed accessors (`getter=`, `setter=`) must also match, because a call to a direct accessor uses a symbol that contains its selector.** A direct accessor whose selector does not match the header's is an error, and a fix-it adds the header's selector. In the example, `isDirty` is the imported Swift name, `@objc(dirty)` keeps the ObjC property name, and the getter's `@objc(isDirty)` gives the selector in `-[Widget isDirty]D`. A stored property cannot rename its accessors. As a result, if the header renames a stored property's accessors, the error recommends a computed property.

**A member of an `@objc @implementation` extension does not become `final`.** Under [SE-0436][se0436], a `final` member is a helper, `@nonobjc` by default, and does not implement the header's declaration of the same name. A note on the missing-implementation error has a fix-it that removes the `final`. A direct class method that implements the header's uses `class`, because `static` includes `final`. A fix-it replaces `static` with `class`. The header's `objc_direct` declaration is already `final`, as is every member imported as `objc_direct`. If the header declares no member of the same name, a `final` member with `@objcDirect` is a helper. Because `@objcDirect` includes `@objc`, ObjC code can call the helper's direct entry point through the generated header.

**Under [SE-0436][se0436], a `private` or `fileprivate` stored property or helper of an `@objc @implementation` extension is implicitly `@objc`.** As a result, the member gets method-list entries, and the class's direct members also access it by message send. `final` keeps the member Swift-only.

**A designated initializer of an `@objc @implementation` class cannot be direct.** Under *Initializers*, a direct designated initializer needs a `final` class. An `@objc @implementation` class cannot be `final`, because the ObjC header declares the class. If the header makes a direct initializer designated, the Swift implementation does not build. A header makes a direct initializer designated in three ways:

* `NS_DESIGNATED_INITIALIZER` on the direct initializer
* no initializer marked designated, which makes every initializer designated, a category's initializer included
* `objc_direct_members` on the class's `@interface` or a class extension, which makes every designated initializer declared there direct

**Before Swift can implement a class whose designated initializers are all direct, its header needs a plain designated initializer.** An example is a redeclared `- (instancetype)init NS_DESIGNATED_INITIALIZER;` that Swift implements as `override init() { super.init() }`.

**The compiler accepts a direct convenience initializer.** Under *Initializers*, a direct convenience initializer must delegate to an initializer that every subclass can override. In an `@objc @implementation` class, a header must declare the initializer that the delegation reaches. The class's header marks its designated initializers `NS_DESIGNATED_INITIALIZER`, at least one of them plain, and does not mark the direct initializers. The implementation writes each direct initializer as a `convenience init`:

```objc
NS_ASSUME_NONNULL_BEGIN
@interface Badge : NSObject
- (instancetype)initWithSize:(NSInteger)size NS_DESIGNATED_INITIALIZER;
- (instancetype)init NS_UNAVAILABLE;
- (instancetype)initWithTag:(NSInteger)tag __attribute__((objc_direct));
- (instancetype)initWithCount:(NSInteger)count __attribute__((objc_direct));
- (instancetype)initWithSeed:(NSInteger)seed __attribute__((objc_direct)) NS_DESIGNATED_INITIALIZER;
// note: remove 'NS_DESIGNATED_INITIALIZER' from 'init(seed:)'; 'Badge' needs a
//       designated initializer that isn't direct
@end
NS_ASSUME_NONNULL_END
```

```swift
@objc @implementation extension Badge {
  init(size: Int) { super.init() }
  @objcDirect convenience init(tag: Int) { self.init(size: tag) }
  @objcDirect init(count: Int) { super.init() }
  // error: a designated initializer in an '@objc @implementation' extension
  //        can't be '@objcDirect' [#ObjCDirect]
  // note: a subclass could neither override nor hide it
  // note: add 'convenience' keyword to make this a convenience initializer
  @objcDirect convenience init(seed: Int) { self.init(size: seed) }
  // error: 'init(seed:)' can't be '@objcDirect': the header makes it a designated
  //        initializer [#ObjCDirect]
}
```

**Only a class method can implement a direct class factory that Swift imports as an initializer, after the header renames it for Swift with `NS_SWIFT_NAME`.** An initializer as the implementation defines an instance method, not the class method, and each ObjC caller of the factory fails to link.

**In an `@objc @implementation`, the direct entry point's visibility comes from the Swift member's access, not from the header.** For an `objc_direct` header member with `visibility("default")`, a Swift implementation exports the symbol only if the Swift member is `public` or the module uses `-enable-testing`. The compiler warns about this member if it is not `public`, and a fix-it makes it `public` (*Visibility from the header* in *Future directions*). Clang's own `@implementation` exports the method, and a property's accessors if Clang synthesizes them. Clang exports a hand-written accessor, such as a class property's accessor, only if its definition repeats the attribute.

**When a class moves to `@objc @implementation`, a client's key-value coding on the class's direct properties raises `NSUnknownKeyException`.** With an ObjC implementation, key-value coding uses the instance variable. But the Swift storage's instance variable has an empty type encoding (*Uses that need the ObjC runtime (2b)*).

**A header property is direct if the header marks it `direct`, or if all of its accessors are direct.** A subscript is direct if its getter is direct, because the getter is its Clang declaration. An accessor that the header declares is direct if, and only if, Clang emits it as direct. An accessor without its own declaration follows its property.

**Swift cannot implement a header property with one direct and one plain accessor, such as a readwrite `@property` with an `objc_direct` redeclaration of its getter.** Subscripts have the same rule. The implementation must match each accessor's directness, not the property's. `@objcDirect` makes both accessors direct. As a result, the compiler rejects the implementation, with or without `@objcDirect`. The error recommends a declaration of the member in a category that ObjC implements.

**The checks of `@objc` protocol witnesses and replacements use the directness of a header member, not of each accessor.** As a result, these checks accept a plain property or subscript with one direct accessor. Few headers declare these members, and Swift's `@objcDirect` cannot make one. A call to the direct accessor through an `@objc` protocol raises an unrecognized-selector exception, or returns `nil` for an optional requirement. A `@_dynamicReplacement(for:)` of the member does not change the direct calls.

**The Swift implementation of a header's direct completion-handler method has a completion-handler parameter, and is not `async`.** An `async` member cannot be direct now (*Future directions*).
