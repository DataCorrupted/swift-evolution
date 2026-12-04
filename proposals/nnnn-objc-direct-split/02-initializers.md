#### Initializers

**A direct initializer must obey three requirements.**

- No subclass can override a direct initializer (2a).
- Exposure to ObjC (1) means that no subclass can hide a direct initializer. Clang rejects a redeclaration of a direct method in a subclass's `@interface`, even as unavailable.
- An initializer must initialize the complete object. In ObjC, an instance variable that no initializer sets stays zero or `nil`. In Swift, a read of a stored property that no initializer set is undefined behavior. Because ObjC can call a direct initializer statically on any receiver, a direct initializer can run on an instance of any subclass. The subclass's stored properties must then be initialized.

These requirements give one rule for each kind of initializer, as this table shows:

| Initializer | Class declared in Swift, `final` | Class declared in Swift, not `final` | Class declared in ObjC, `@objc @implementation` included |
|---|---|---|---|
| Designated | Accepted | Rejected | Rejected |
| Convenience | Accepted | Accepted if every `self.init` reaches an initializer that every subclass can override | Accepted if every `self.init` reaches an initializer that a header declares and every subclass can override |
| `required` | Rejected | Rejected | Rejected |

* **A direct designated initializer needs a `final` class.** On a subclass instance, this initializer skips the subclass's initialization, because it initializes its own class's stored properties and then calls `super.init`. In a `final` class, this initializer cannot run on a subclass instance, because the class has no subclasses. The `final` requirement does not affect ObjC code. ObjC cannot subclass a Swift class, because the generated header marks each Swift class `objc_subclassing_restricted`. A `required` initializer cannot be direct (2a), because every subclass overrides it, explicitly or by inheritance. An `@objc @implementation` class cannot be `final` (*`@objc @implementation`*).
* **Any class can have a direct convenience initializer if every `self.init` in it reaches an initializer that every subclass can override.** This delegation can also go through other direct convenience initializers, or through a convenience initializer that a header declares. On a subclass instance, this delegation runs the subclass's initialization, or traps if the subclass does not inherit the initializer that it reaches. The subclass's stored properties never stay uninitialized. In a class that is not `final`, a `self.init` in a direct convenience initializer is an error if it names:

  - an `internal` or `package` designated initializer of an `open` class, which a subclass outside the module (for `internal`) or the package (for `package`) cannot override
  - a `private` designated initializer, which no subclass can override, or a `fileprivate` one, which a subclass in another file cannot override
  - in a class declared in ObjC, `@objc @implementation` included, a designated initializer that no header declares, which a subclass cannot override
  - in a class declared in ObjC, a direct designated initializer that a header declares, which no subclass can override
  - a convenience initializer that is not direct and that Swift declares, also if its own delegation is correct. The check does not follow this delegation, which can go into another module. The developer can delegate to a designated initializer instead, or make the convenience initializer `@objcDirect`, so that the compiler also checks it.

  **The compiler accepts a delegation to another `@objcDirect` initializer, which it checks in the same way.** The delegation check examines only the initializer that each `self.init` names. The check also accepts a convenience initializer that a header declares, such as `-init` in a class whose header marks another initializer `NS_DESIGNATED_INITIALIZER`. In ObjC, a convenience initializer must delegate by a message to `self`, which runs the subclass's initialization on a subclass instance. Clang warns about ObjC code that breaks this rule, for example a class with no `-init` of its own. If the ObjC code ignores the warning, the subclass's stored properties can stay zero, also without `@objcDirect`.

  In this `open` class, the compiler accepts `init(half:)` and rejects `init(raw:)` and `init(full:)`:

  ```swift
  open class Gauge: NSObject {
    public init(level: Int) { super.init() }
    init(module: Int) { super.init() }
    // note: 'init(module:)' is 'internal', so a subclass in another module can't
    //       override it
    public convenience init(percent: Int) { self.init(level: percent) }
    // note: 'init(percent:)' is a convenience initializer that isn't
    //       '@objcDirect'
    @objcDirect public convenience init(half: Int) { self.init(level: half / 2) }
    @objcDirect public convenience init(raw: Int) { self.init(module: raw) }
    // error: an '@objcDirect' initializer must delegate to an initializer every
    //        subclass can override [#ObjCDirect]
    @objcDirect public convenience init(full: Int) { self.init(percent: full) }
    // error: an '@objcDirect' initializer must delegate to an initializer every
    //        subclass can override [#ObjCDirect]
  }
  ```

**Swift code cannot subclass an ObjC class that has a direct designated initializer.** The compiler rejects this subclass, or an `@objc @implementation` of it, if the class or an ObjC ancestor declares the initializer. The reason is that ObjC code can run the initializer statically on a subclass instance and skip the subclass's initialization. An example is a factory `+[Base make]` that calls `-[Base initWithSeed:]D`.

**A Swift `self.init` calls a direct designated initializer declared in ObjC statically on an instance whose class is the declaring class.** A message send to the initializer fails, because it has no method-list entry. The Swift caller and the ObjC definition must use the same ABI, or the link fails. Without the flag, the caller and the definition must also be in the same image. On a subclass instance, there are two cases:

* If a class below the declaring class implements the selector, this `self.init` sends the message. If this subclass inherits the initializer, its synthesized override runs. If not, the subclass's stub for the initializer runs and traps.
* In the other cases, this `self.init` calls the initializer statically, as ObjC does.

**Until the next language mode, the subclass check only warns, in the `ObjCDirect` group** (*Source compatibility*).

**The subclass check skips a direct initializer that a category declares on a class whose header marks no designated initializer.** Swift imports this initializer as designated. But a check that includes it rejects every Swift subclass of the class when a category in any module declares one. This initializer can still skip a subclass's initialization (*Initializers declared direct in ObjC categories* in *Future directions*).
