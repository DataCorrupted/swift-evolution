#### Initializers

**The rules in this section are for direct initializers declared in ObjC, because a Swift initializer cannot be direct** (*Overriding (2a)*).

**Swift code cannot subclass an ObjC class that has a direct designated initializer.** The compiler rejects this subclass, or an `@objc @implementation` of it, if the class or an ObjC ancestor declares the initializer. The reason is that ObjC code can run the initializer statically on a subclass instance and skip the subclass's initialization. An example is a factory `+[Base make]` that calls `-[Base initWithSeed:]D`. The subclass check skips direct convenience initializers, because an ObjC convenience initializer must delegate by a message to `self`, which runs the subclass's initialization.

**A Swift `self.init` calls a direct designated initializer declared in ObjC statically on an instance whose class is the declaring class.** A message send to the initializer fails, because it has no method-list entry. The Swift caller and the ObjC definition must use the same ABI, or the link fails. Without the flag, the caller and the definition must also be in the same image. On a subclass instance, there are two cases:

* If a class below the declaring class implements the selector, this `self.init` sends the message. If this subclass inherits the initializer, its synthesized override runs. If not, the subclass's stub for the initializer runs and traps.
* In the other cases, this `self.init` calls the initializer statically, as ObjC does.

**Until the next language mode, the subclass check only warns, in the `ObjCDirect` group** (*Source compatibility*).

**The subclass check skips a direct initializer that a category declares on a class whose header marks no designated initializer.** Swift imports this initializer as designated. But a check that includes it rejects every Swift subclass of the class when a category in any module declares one. This initializer can still skip a subclass's initialization (*Initializers declared direct in ObjC categories* in *Future directions*).
