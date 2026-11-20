## ABI compatibility

The proposal changes code generation only for declarations with `@objcDirect`, and for uses of members imported as `objc_direct`. In a module built with `-fobjc-direct-precondition-thunk`, a call to an imported direct member goes through Clang's precondition thunk to the direct symbol. When Clang makes the precondition-thunk ABI its default, code that a new toolchain compiles references the direct symbols without the flag. A static library or an object file that an older Clang compiled without the flag then needs a rebuild.

**An added or removed `@objcDirect` changes the member's ObjC ABI.** The symbol changes, and the member leaves or returns to the method list (and, for a property, the property list). Calls change between message sends and direct calls.

| Change | ObjC client built against the previous version | Swift client built against the previous version |
|---|---|---|
| Add `@objcDirect` to a plain `@objc` member | Launches, then raises an unrecognized-selector exception at the first call. | Static calls work if the member was already `final`. If not, with library evolution, fails to launch, because the dispatch thunk no longer exists. A dynamic use fails: an `AnyObject` call returns `nil`, and `perform(_:)` raises an unrecognized-selector exception. |
| Remove `@objcDirect` from a member that stays `@objc` | Fails to launch: `Symbol not found: _-[Class sel]D`. | Works if the member stays `final`. If not, with library evolution, fails to launch, as with a removed `final`. The library exports the member's dispatch thunk instead of its native entry point. |
| Add `@objcDirect` to a `final` member that is not exposed to ObjC | Works: the member gets a direct entry point. | Works: no Swift symbol changes. |
| Remove `@objcDirect` where it was the member's only source of `@objc` | Fails to launch. A rebuild also fails, because the member leaves the generated header. | The same as for a member that stays `@objc`. |
| Remove a `public` direct member | Fails to launch: `Symbol not found: _-[Class sel]D`, also if each call has a guard. | Fails to launch, as for any removed `public` member. |
| Move a direct member to a superclass | Fails to launch: the symbol names the declaring class. | Fails to launch. Library evolution accepts the move only if the subclass keeps a redeclaration that forwards to the superclass. But a subclass cannot redeclare a direct member. |
| Give the class a new `@objc(Name)`, or change the member's selector | Fails to launch: the symbol contains the class name and the selector. | Works: no Swift symbol changes. |
| Change a direct property to `@objc dynamic`, for key-value observing | Fails to launch. | Fails to launch if the class is not `final`, because the library no longer exports the native accessors. In a `final` class, the client still calls the native getter and setter, which send no change notifications. An in-place change, such as `+=`, fails to launch. |
| Make a member with a common selector, such as `title`, direct | Also breaks ObjC source (*Source compatibility*). | No other effect. |

A Swift client of a member that an ObjC header declares calls the ObjC entry point, and gets the ObjC column's result.

A new direct member, or a changed or removed `internal` direct member that is not `@usableFromInline`, does not affect clients built against the previous version.

A Swift client needs no flag and no feature for a direct member declared in Swift, because it calls the member's native entry point.

For Swift clients, `@objcDirect` on a `public` or `@usableFromInline` member has the ABI effect of `final`, in a class with library evolution. The attribute removes the member's dispatch thunk and method descriptor, and the class's method lookup function if the member was its last vtable entry.

For Swift clients, a new `@objcDirect` breaks API, because it prevents overrides, `AnyObject` lookup, and `#selector` and `#keyPath` references. A removed `@objcDirect` does not break API for Swift clients, because the change only removes limits. For ObjC clients, an added `@objcDirect` or a new direct member breaks source with a use of the selector that Clang rejects (*Implications on adoption*). `swift-api-digester -abi` does not find most of the ABI breaks above, for Swift and ObjC clients, because it skips `@objc` declarations. A comparison of the exported symbols of the two versions finds each change that makes a client fail to launch.
