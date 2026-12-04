## Source compatibility

`@objcDirect` needs the `ObjCDirect` feature, which also enables `-fobjc-direct-precondition-thunk` (*Implications on adoption*). In current language modes, code built without the feature or `-fobjc-direct-precondition-thunk` gets only these changes that can affect if it compiles, links or runs correctly:

* warnings that `-Wwarning ObjCDirect` can enable
* an error for an `AnyObject` lookup of a header property that the header does not mark `direct`, but whose accessors are all direct
* an error for an `@objc @implementation` member whose directness does not match its header declaration, or whose header declaration has one direct and one plain accessor
* an error for a plain member with the selector of a direct method in the module's own header
* a static call for a `self.init` delegation to an imported direct initializer, or to the copy of one that Swift gives an imported subclass
* an error for a custom attribute `@objcDirect`, such as a property wrapper or a macro, unless the code writes `@MyModule.objcDirect`

The errors for an `@objc @implementation` member and a plain member reject only incorrect code. In this code, a direct call fails to link, or direct calls and message sends run different implementations. The error for an `AnyObject` lookup rejects a lookup that returns `nil` for each instance of the property's class.

The static `self.init` call replaces the old message send, which fails with an unrecognized selector. But a designated initializer still sends the message on an instance of a subclass that overrides it (*Initializers* in *Semantics*). The static call needs the initializer's symbol, also if the delegation never runs. As a result, a delegation to an initializer in another image can now fail to link.

In any Swift module built with `-fobjc-direct-precondition-thunk`, with or without the feature, calls to imported `objc_direct` methods reference `D`-suffixed symbols. As a result, the ObjC files that define these methods must also use the flag (*Linking and visibility*).

For members declared `objc_direct` in ObjC and implemented outside the module, the compiler also rejects the uses below. Where the feature is on, the diagnostics are warnings in the `ObjCDirect` group. In the next language mode, these diagnostics are errors in every module:

* a direct member that witnesses an `@objc` protocol requirement, required or optional
* `#selector` or `#keyPath` that names a direct member, or a key path literal through a direct property that goes to a key-value observing method
* `@_dynamicReplacement(for:)` of a direct member
* a Swift subclass, or an `@objc @implementation` of a subclass, of an ObjC class with a direct designated initializer declared in that class or an ObjC ancestor (*Initializers* in *Semantics*)

A direct member with a common selector, such as `title`, also breaks ObjC source. Under ARC, `[obj title]` on an `id` receiver becomes a Clang error in every ObjC file that imports the direct declaration. The error occurs also if `obj` is an instance of an unrelated class. To prevent the break, give the member another selector with `@objc(name)`, or remove `@objcDirect`.
