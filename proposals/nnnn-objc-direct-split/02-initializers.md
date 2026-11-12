#### Initializers

**A direct initializer must meet three requirements.**

- No subclass can override a direct initializer (2a).
- Exposure to ObjC (1) means no subclass can hide a direct initializer either: Clang forbids redeclaring a direct method in a subclass's `@interface`, even as unavailable.
- An initializer must initialize the whole object. In ObjC, if an object is partially initialized the rest of the member stays `nil`, but in Swift this is undefined behavior. ObjC can call a direct initializer statically on any receiver, so a direct initializer may run on an instance of any subclass, and the subclass's stored properties must end up initialized.

These requirements give one rule for each kind of initializer:

* **A direct designated initializer requires a `final` class.** A designated initializer initializes its own class's stored properties and then calls `super.init`, so on a subclass instance it would skip the subclass's initialization. In a `final` class, a direct designated initializer can't run on a subclass instance, because the class has no subclasses. Requiring `final` takes nothing from ObjC code, since ObjC can't subclass a Swift class: the generated header marks every Swift class `objc_subclassing_restricted`. A `required` initializer can't be direct (2a), because it must be inherited. An `@objc @implementation` class can't be `final`, so its direct initializers must be convenience initializers (see *`@objc @implementation`*).
* **A direct convenience initializer is allowed in any class, as long as every `self.init` in it reaches an initializer that every subclass can override.** On a subclass instance, delegating to such an initializer runs the subclass's own initialization, or traps if the subclass doesn't inherit it, instead of leaving the subclass's stored properties uninitialized. A `self.init` in a direct convenience initializer is rejected when it reaches:

  - an `internal` initializer of an `open` class, which a subclass in another module can't override, or a `package` one, which a subclass outside the package can't override;
  - a `private` initializer, which no subclass can override, or a `fileprivate` one, which a subclass in another file can't override;
  - in a class declared in ObjC, `@objc @implementation` included, an initializer that no header declares, which a subclass can't override;
  - in a class declared in ObjC, a direct designated initializer that a header declares, which no subclass can override.

  Delegating to another `@objcDirect` initializer is fine, since that initializer is checked the same way. In the following `open` class, `init(half:)` is accepted and `init(raw:)` is rejected:

  ```swift
  open class Gauge: NSObject {
    public init(level: Int) { super.init() }
    init(module: Int) { super.init() }
    // note: 'init(module:)' is 'internal', so a subclass in another module can't
    //       override it
    @objcDirect public convenience init(half: Int) { self.init(level: half / 2) }
    @objcDirect public convenience init(raw: Int) { self.init(module: raw) }
    // error: an '@objcDirect' initializer must delegate to an initializer every
    //        subclass can override [#ObjCDirect]
  }
  ```

  Adding `@objcDirect` to a convenience initializer of an `open` class can break subclasses in other modules, since no subclass can redeclare a direct convenience initializer (see *Overriding (2a)*). In a class that isn't `final`, making a convenience initializer direct removes only that initializer's selector and method-list entry, not those of the initializer it delegates to.

**An initializer declared direct in ObjC keeps its existing behavior.** This proposal adds no rules for it; *Initializers of ObjC-declared classes* in *Future directions* covers its existing problems.
