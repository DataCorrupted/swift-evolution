#### Initializers

**The rules in this section are for direct initializers declared in ObjC, because a Swift initializer cannot be direct** (*Overriding (2a)*).

**The compiler diagnoses a Swift subclass of an ObjC class that has a direct designated initializer.** The diagnostic also applies to an `@objc @implementation` of the subclass, and to a direct designated initializer that an ObjC ancestor declares. ObjC code can run a direct designated initializer statically on a subclass instance, and skip the subclass's initialization. An example is a factory `+[Base make]` that calls `-[Base initWithSeed:]D`. The subclass check skips direct convenience initializers, because an ObjC convenience initializer must delegate by a message to `self`, which runs the subclass's initialization. The subclass check also skips a subclass that declares no stored property and no designated initializer, because this subclass adds no initialization to skip. A Swift superclass of this subclass gets the diagnostic if the superclass adds initialization. A subclass with a stored property keeps the diagnostic, also if the property has an initial value, because the subclass's initializer sets this value.

**A Swift `self.init` calls a direct designated initializer declared in ObjC statically on an instance whose class is the declaring class.** A message send to the initializer fails, because it has no method-list entry. Without the flag, the Swift caller and the ObjC definition must be in the same image, because the default ABI hides the symbol. On a subclass instance:

* If a class below the declaring class implements the selector, this `self.init` sends the message. If this subclass inherits the initializer, its synthesized override runs. If not, the subclass's stub for the initializer runs and traps.
* In the other cases, this `self.init` calls the initializer statically, as ObjC does.

**A Swift `self.init` calls a direct convenience initializer or class factory declared in ObjC statically, as ObjC does.**

**Until the next language mode, the subclass check only warns** (*Uses that need the ObjC runtime (2b)*). But if the module's generated header declares a subclass that the check diagnoses, the header redeclares the direct initializer in this subclass, and Clang rejects this redeclaration. As a result, each ObjC file that imports the header fails to compile, also in a framework's clients. Without the feature, no Swift warning gives the cause of the failure. The generated header does not redeclare the inherited direct initializer in a subclass that declares no stored property and no designated initializer. A `private` or `fileprivate` subclass stays out of the generated header.

**The subclass check skips a direct initializer that a category declares on a class whose header marks no designated initializer.** Swift imports this initializer as designated. But a check that includes it rejects every Swift subclass of the class when a category in any module declares one. A direct initializer that a category declares can still skip a subclass's initialization (*Initializers declared direct in ObjC categories* in *Future directions*).
