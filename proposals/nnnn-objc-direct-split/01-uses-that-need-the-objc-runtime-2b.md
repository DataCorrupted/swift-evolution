#### Uses that need the ObjC runtime (2b)

**No runtime lookup finds a direct member.** Code that uses the member through the runtime fails at run time, or operates with no error as if the member is not there. The checks below change these failures into compile-time diagnostics. For members declared `objc_direct` in ObjC, the new checks are warnings until the next language mode, because older code can already have these uses. Because a direct member declared in Swift cannot be older than the attribute, its checks are errors in every module. A direct member that a module implements with `@objc @implementation` must have `@objcDirect`, and its checks are errors in that module for the same reason:

| Use of a direct member | Declared in Swift, or implemented with `@objc @implementation` in this module | Declared `objc_direct` in ObjC |
|---|---|---|
| An override or a reuse of its selector (2a), or a use through `AnyObject` | Error | Error |
| Each other use that this section rejects | Error | Warning in the `ObjCDirect` group, and an error in the next language mode |

A plain property or subscript can get the selector of a direct method of its class from its own name or a property-level `@objc(name)`. For a method from another module's header, the property or subscript also gets the warning, because Swift accepted it before this proposal. `-Werror ObjCDirect` makes the warnings errors early. In a module that does not enable the feature, the warnings are off by default, and `-Wwarning ObjCDirect` enables them.

**`#selector` cannot name a direct member.** A direct member cannot be an `@IBAction` or `@IBSegueAction` method, because a nib or storyboard calls the action by selector. Also, a direct member cannot be `dynamic`, written or from `@NSManaged`, and cannot replace or have a replacement through `@_dynamicReplacement(for:)`. `-enable-implicit-dynamic` makes declarations implicitly `dynamic` so that tools such as previews can replace function bodies while the program runs. Because this flag skips direct members and does not reject them, a module with direct members still builds with it.

**A use of a direct member through `AnyObject` is an error.** `AnyObject` lookup skips direct members, because a call through `AnyObject` is a message send.

**A direct member cannot witness an `@objc` protocol requirement, required or optional.** For a property declared in ObjC with one direct and one plain accessor, the check applies if the requirement uses the direct accessor. A direct member can still witness a Swift protocol requirement, which Swift calls through a witness table. Under another Swift name, a direct member cannot have the selector of a requirement of an `@objc` protocol that its class or a superclass adopts. An example is `NSObjectProtocol`'s `hash`. A generated header with a direct method that implements a protocol requirement does not compile, because Clang rejects this method:

```swift
class Item: NSObject {
  @objc(hash) @objcDirect func myHash() -> Int { 0 }
  // error: instance method 'myHash()' cannot be '@objcDirect': its Objective-C
  //        selector 'hash' is a requirement of protocol 'NSObjectProtocol', and
  //        a method that implements a protocol requirement cannot be direct
}
```

**The compiler rejects each use of a direct property through key-value coding that it can find.** A direct property cannot be an `@IBOutlet`, `@IBInspectable` or `@GKInspectable` property, which key-value coding sets. `#keyPath` also cannot name a direct property. Foundation's key-value observing methods cannot take a key path literal through a direct property, because a direct setter sends no change notifications. A key path through a direct property declared in Swift has no key-value coding string. As a result, `NSSortDescriptor`'s key path initializers and `NSExpression(forKeyPath:)` also cannot take a literal key path through this property. A key path through a property declared `objc_direct` in ObjC keeps its string. The reason is that key-value coding uses the property's instance variable, if it has one, when ObjC implements the class.

**`#keyPath` still rejects a property declared `objc_direct` in ObjC.** A literal key path as an argument to `NSSortDescriptor` or `NSExpression` is a read-only use that the compiler can find. But `#keyPath` gives a string that any string-keyed API can take, such as a key-value observing method or `setValue(_:forKey:)`. The compiler does not check where each string goes. If this module implements the property with `@objc @implementation`, `NSSortDescriptor`'s key path initializers and `NSExpression(forKeyPath:)` also cannot take a literal key path through it. The reason is that key-value coding raises on a direct property implemented in Swift.

**Key-value coding on a direct property implemented in Swift raises `NSUnknownKeyException` at run time.** When key-value coding finds no accessor, it uses the instance variable. For a direct property, this access can write the storage and skip `willSet` and `didSet`. The access can also store an object without a retain, because a Swift class gives the runtime no instance-variable layout. To stop this access, a direct stored property's instance variable has an empty type encoding, as Swift storage that is not `@objc` has. Key-value observing never sends automatic notifications for a direct property, because the direct setter does not go through it. Observations that need the property's value raise, such as observations with `.initial` and `.new`. `@objc dynamic` stays recommended for key-value observing.

**A key path through a direct property still works for uses in Swift, such as `KeyPathComparator`.**

#### Receivers of the wrong class (2c)

**A direct call runs the member's implementation on any receiver.** If the receiver is not an instance of the member's class, the behavior is undefined. A message send forwards in this case, or raises an unrecognized-selector exception that code can catch. Because Clang rejects direct calls on `id`, `Class` and `super` receivers, a wrong-class receiver can only have the member's class as its static type. An example is a proxy cast to that class (*Appendix: violations that the compilers cannot diagnose*).
