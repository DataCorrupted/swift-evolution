#### `@objc @implementation`

**In an `@objc @implementation` extension, a direct member must match the header, because every caller compiles against it.** `@objcDirect` goes exactly where the header says `objc_direct`; otherwise the header's callers and the Swift implementation disagree on the member's ABI and violate both rule (1) and (2):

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

**Renamed accessors (`getter=`, `setter=`) must match too, since callers reach a direct property's accessors through symbols spelled with their selectors.** A mismatched accessor selector will fail to link (see *Alternatives considered*). In the example, `isDirty` is the imported Swift name, `@objc(dirty)` keeps the ObjC property name, and the getter's `@objc(isDirty)` gives the selector in `-[Widget isDirty]D`. A stored property cannot rename its accessors, so a stored property whose header renames them has to become a computed property over separate storage.

**A member of an `@objc @implementation` extension isn't made `final`.** Under [SE-0436][se0436], `final` makes a member a Swift-only helper instead of the implementation of the header's declaration, so a direct member written `final` leaves the header's declaration unimplemented, and the resulting error doesn't point at the `final`. The header's `objc_direct` declaration is already `final`, as every member imported as `objc_direct` is.

**A designated initializer of an `@objc @implementation` class can't be direct.** *Initializers* allows a direct designated initializer only in a `final` class, and an `@objc @implementation` class can't be `final`, since its declaration is the ObjC header's. If the header makes a direct initializer designated, the Swift implementation doesn't build. A header makes a direct initializer designated in three ways:

* by marking the direct initializer `NS_DESIGNATED_INITIALIZER`;
* by marking no initializer designated, which makes every initializer designated, including a category's;
* with `objc_direct_members` on the class's `@interface` or a class extension, which makes every designated initializer declared there direct.

Before Swift can implement a class whose designated initializers are all direct, its header needs a designated initializer that isn't direct, such as a redeclared `- (instancetype)init NS_DESIGNATED_INITIALIZER;` implemented as `override init() { super.init() }`.

**A direct convenience initializer is allowed.** As *Initializers* requires, a direct convenience initializer must delegate to an initializer every subclass can override, which in an `@objc @implementation` class means one a header declares. The class's header marks its designated initializers `NS_DESIGNATED_INITIALIZER`, at least one of them not direct, and leaves the direct ones unmarked; the implementation writes each direct initializer as a `convenience init`:

```objc
@interface Badge : NSObject
- (instancetype)initWithSize:(NSInteger)size NS_DESIGNATED_INITIALIZER;
- (instancetype)init NS_UNAVAILABLE;
- (instancetype)initWithTag:(NSInteger)tag __attribute__((objc_direct));
- (instancetype)initWithCount:(NSInteger)count __attribute__((objc_direct));
- (instancetype)initWithSeed:(NSInteger)seed __attribute__((objc_direct)) NS_DESIGNATED_INITIALIZER;
// note: remove 'NS_DESIGNATED_INITIALIZER' from 'init(seed:)'; 'Badge' needs a
//       designated initializer that isn't direct
@end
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
  // note: a subclass could neither override nor hide it
}
```

**In the module that implements an `@objc @implementation` class, Swift calls a direct member through the implementation's native entry point when possible.** These native calls include calls between members of the extension, `self.init` delegation, accessors, `super`, key paths and protocol witnesses. Two kinds of call in the implementing module still go through Clang's precondition thunk: a call whose signature differs from the implementation's Swift type although the `@objc @implementation` check accepts it, such as an implementation returning `String!` for a nonnull `NSString *`, or one whose block parameter differs in `@Sendable`; and a call in code that other modules can inline, such as an `@inlinable` function, since those modules can't see the implementation. Other modules call through Clang's precondition thunk to the direct entry point because they only see the header. Non-direct members still call each other through `objc_msgSend`, as [SE-0436][se0436] specifies; a direct member has no dynamism to preserve.

**In an `@objc @implementation`, the direct entry point's visibility, comes from the Swift member's access instead of the header.** For an `objc_direct` header method with `visibility("default")`, Clang's own `@implementation` exports the symbol, but a Swift implementation hides the symbol unless the Swift member is `public`, and callers in other images then fail to link (see *Visibility from the header* in *Future directions*).

**Swift cannot implement a header property with only one direct accessor, such as a `@property` whose getter alone is redeclared `objc_direct`.** Subscripts behave the same way. `@objcDirect` makes both accessors direct, so writing `@objcDirect` on such a property is rejected as a mismatch. As [SE-0436][se0436] allows, such a property can instead be implemented in ObjC: move its declaration to a named category in the header, and implement that category in ObjC. The property's storage stays in the Swift implementation, and the ObjC category can reach that storage only through a member that the header declares. Calling a partly direct property of a class implemented in ObjC works from Swift, under the flag rule in *Linking and visibility*.

**A header's direct completion-handler method is implemented with an explicit completion-handler parameter, not as an `async` method.** An `async` member can't be direct yet (see *Future directions*).
