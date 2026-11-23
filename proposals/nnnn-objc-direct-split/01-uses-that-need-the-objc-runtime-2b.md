#### Uses that need the ObjC runtime (2b)

**No runtime lookup finds a direct member.** Code that uses the member through the runtime fails at run time, or operates with no error as if the member is not there. The checks below change these failures into compile-time diagnostics.

**A check of a use is an error if the use cannot be older than the attribute, or if no correct code has the use.** A direct member that Swift declares cannot be older than the attribute. As a result, each new check of its uses is an error in every module. A direct member that the module implements with `@objc @implementation` must have `@objcDirect`, so each new check of its uses is also an error. For the other members declared `objc_direct` in ObjC, a check is a *staged warning* if some older code with the use operates correctly. For example, a `#selector` can give only a selector name to a log. A staged warning is in the `ObjCDirect` group, and becomes an error in every module in the next language mode. Each rejection that the table below and the key-value table do not show is an error. The table below shows if each other diagnostic is an error or a warning:

| Diagnostic | Declared in Swift, or implemented with `@objc @implementation` in this module | Declared `objc_direct` in ObjC and not implemented in Swift in this module |
|---|---|---|
| An override, or a reuse of the member's selector (2a) | Error | Error |
| A plain method with the selector of a direct method in the module's own header, or a use through `AnyObject` that finds only direct members | Error | Error |
| `#selector`, `#keyPath`, an `@objc` protocol witness, or `@_dynamicReplacement(for:)` | Error | Staged warning |
| A key path literal to `observe(_:options:changeHandler:)` or `publisher(for:options:)` | Error | Warning in the `ObjCDirect` group, in every language mode |
| A Swift subclass of a class with a direct designated initializer, if the subclass declares a stored property or a designated initializer (*Initializers*) | Not applicable | Staged warning |
| A `Selector("…")` that names only direct members, which gets the warning for a selector that no method declares | Warning, not in the `ObjCDirect` group | Warning, not in the `ObjCDirect` group |
| A directness or accessor selector that does not match the header (*`@objc @implementation`*) | Error | Not applicable |
| A hidden Swift implementation of a member that the header exports (*`@objc @implementation`*) | Warning in the `ObjCDirect` group, in every language mode | Not applicable |

**The `ObjCDirect` warnings are on by default in a module with the feature, and off by default in a module without the feature.** `-Wwarning ObjCDirect` enables the warnings, and `-Werror ObjCDirect` makes the warnings errors. The warnings are off without the feature, so that a change of Clang's default ABI has no effect on Swift modules (*Implications on adoption*). If the precondition-thunk ABI enabled the warnings, the change of Clang's default would enable them in every module. Then a module with `-warnings-as-errors` would fail to build if it has a use that the warnings find.

**A direct member cannot have an attribute or a use that needs the ObjC runtime to find or replace it by selector.** A direct member cannot be an `@IBAction` or `@IBSegueAction` method, because a nib or storyboard calls the action by selector. Also, a direct member cannot be `dynamic`, written or from `@NSManaged`, and cannot replace or have a replacement through `@_dynamicReplacement(for:)`. `-enable-implicit-dynamic`, which tools such as previews use, skips direct members, so a module with direct members still builds with this flag.

**`AnyObject` lookup skips direct members, because a call through `AnyObject` is a message send.** A use that finds only a direct member is an error. A use that also finds a plain member with the same selector compiles, and can fail at run time (*Appendix: violations that the compilers cannot diagnose*).

**A direct member cannot witness an `@objc` protocol requirement, required or optional.** A direct member can still witness a Swift protocol requirement, which Swift calls through a witness table. Under another Swift name, a direct member cannot have the selector of a requirement of an `@objc` protocol that its class or a superclass adopts. An example is `NSObjectProtocol`'s `hash`. A generated header with a direct method that implements a protocol requirement does not compile, because Clang rejects this method:

```swift
class Item: NSObject {
  @objc(hash) @objcDirect func myHash() -> Int { 0 }
  // error: instance method 'myHash()' cannot be '@objcDirect': its Objective-C
  //        selector 'hash' is a requirement of protocol 'NSObjectProtocol', and
  //        a method that implements a protocol requirement cannot be direct
}
```

**The compiler checks each use of a direct property through key-value coding that it can find:**

| Use | Declared in Swift, or implemented with `@objc @implementation` in this module | Declared `objc_direct` in ObjC and not implemented in Swift in this module |
|---|---|---|
| `@IBOutlet`, `@IBInspectable` or `@GKInspectable` | Error | Not applicable |
| `#keyPath` | Error | Staged warning |
| A key path literal to `observe(_:options:changeHandler:)` or `publisher(for:options:)` | Error | Warning in the `ObjCDirect` group, in every language mode |
| A key path literal to `NSSortDescriptor(keyPath:ascending:)`, `NSExpression(forKeyPath:)`, or a method that sends change notifications by hand, such as `willChangeValue(for:)` | Error | Accepted |
| A key path that only Swift uses, such as with `KeyPathComparator` | Accepted | Accepted |
| Key-value coding at run time | Raises `NSUnknownKeyException` | Can use the instance variable of an ObjC implementation |

**A direct setter sends no automatic change notifications.** But an ObjC setter can send the notifications by hand, and an observation of the property then operates correctly. As a result, for a property declared `objc_direct` in ObjC and not implemented in Swift in this module, the check of `observe(_:options:changeHandler:)` and `publisher(for:options:)` stays a warning in every language mode. A key path through a property that Swift declares has no key-value coding string, so each key-value API traps on it. For a property that Swift declares, the check of `NSSortDescriptor` and `NSExpression` rejects no correct code. Without a compile-time check, a key-value API can trap late, for example in a sort that runs rarely. A key-value trap message does not say that the property is direct. A key path through a property declared `objc_direct` in ObjC keeps its string. The compiler still diagnoses a `#keyPath` through a property declared `objc_direct` in ObjC, because any string-keyed API can take its string, such as `setValue(_:forKey:)`.

**A direct stored property that Swift implements has an instance variable with an empty type encoding, so key-value coding raises.** Through the instance variable, key-value coding could skip `willSet` and `didSet`. Key-value coding could also store an object without a retain, because a Swift class gives the runtime no instance-variable layout. An observation with `.initial` and `.new` together raises. `@objc dynamic` stays recommended for key-value observing.

#### Receivers of the wrong class (2c)

**A direct call runs the member's implementation on any receiver.** If the receiver is not an instance of the member's class, the behavior is undefined. A message send forwards in this case, or raises an unrecognized-selector exception that code can catch. Clang rejects direct calls on `id` and `super` receivers, and on `Class` receivers other than `self` under ARC. As a result, a wrong-class receiver can only have the member's class as its static type. An example is a proxy cast to that class (*Appendix: violations that the compilers cannot diagnose*).
