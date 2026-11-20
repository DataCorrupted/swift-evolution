## Source compatibility

In current language modes, code without the `ObjCDirect` feature or `-fobjc-direct-precondition-thunk` gets only these changes that can affect if it compiles, links or runs correctly:

* warnings that `-Wwarning ObjCDirect` can enable
* a warning for a `Selector("…")` that names only direct members, in place of the warning that recommends `#selector`
* an error for an `AnyObject` lookup of a header property that the header does not mark `direct`, but whose accessors are all direct
* an error for an `@objc @implementation` member whose directness does not match its header declaration, or whose header declaration has one direct and one plain accessor
* an error for a plain method with the selector of a direct method in the module's own header
* a static call for a `self.init` delegation to an imported direct initializer, or to the copy of one that Swift gives an imported subclass
* an error for a custom attribute `@objcDirect`, such as a property wrapper or a macro, unless the code writes `@MyModule.objcDirect`. Each new built-in attribute has this effect on a custom attribute with the same name.

The errors for an `@objc @implementation` member and a plain method reject only incorrect code. In the rejected code, a direct call fails to link, or direct calls and message sends run different implementations. The error for an `AnyObject` lookup rejects a lookup that returns `nil` for each instance of the property's class.

The static `self.init` call replaces the old message send, which fails with an unrecognized selector. But a designated initializer still sends the message on an instance of a subclass that overrides it (*Initializers* in *Semantics*). The static call needs the initializer's symbol, also if the delegation never runs. As a result, a delegation to an initializer in another image can now fail to link.

Code built with `-fobjc-direct-precondition-thunk`, with or without the feature, must also follow the flag rule of *Linking and visibility*.

The `ObjCDirect` feature also enables the staged warnings of the table in *Uses that need the ObjC runtime (2b)*.

No upcoming feature flag is necessary, because `-Werror ObjCDirect` makes the staged warnings errors early. `-Werror ObjCDirect` also makes the warning about a hidden Swift implementation an error.

A direct member with a common selector, such as `title`, also breaks ObjC source. Under ARC, `[obj title]` on an `id` receiver becomes a Clang error in every ObjC file that imports the direct declaration. Clang also rejects `[obj title]` if `obj` is an instance of an unrelated class (*Implications on adoption*, step 6).
