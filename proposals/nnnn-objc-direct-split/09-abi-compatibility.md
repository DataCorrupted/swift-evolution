## ABI compatibility

The proposal changes code generation only for declarations with `@objcDirect`, and for uses of members imported as `objc_direct`. In a module built with `-fobjc-direct-precondition-thunk`, a call to an imported direct member goes through Clang's precondition thunk to the `D`-suffixed symbol.

**An added or removed `@objcDirect` changes the member's ObjC ABI.** The symbol changes, and the member leaves or returns to the method list (and, for a property, the property list). Calls change between message sends and direct calls.

| Change | ObjC client built against the previous version | Swift client built against the previous version |
|---|---|---|
| Add `@objcDirect` to a plain `@objc` member | Launches, then raises an unrecognized-selector exception at the first call. | Works if the member was already `final`. If not, with library evolution, fails to launch, because the dispatch thunk no longer exists. |
| Remove `@objcDirect` from a member that stays `@objc` | Fails to launch: `Symbol not found: _-[C sel]D`. | Works if the member stays `final`. If not, with library evolution, fails to launch, as with a removed `final`. The library exports the member's dispatch thunk instead of its native entry point. |
| Add `@objcDirect` to a `final` member that is not exposed to ObjC | Works: the member gets a direct entry point. | Works: no Swift symbol changes. |
| Remove `@objcDirect` where it was the member's only source of `@objc` | Fails to launch. A rebuild also fails, because the member leaves the generated header. | The same as for a member that stays `@objc`. |
| Remove a `public` direct member | Fails to launch: `Symbol not found: _-[C sel]D`, also if each call has a guard. | Fails to launch, as for any removed `public` member. |
| Move a direct member to a superclass | Fails to launch: the symbol names the declaring class. | Fails to launch. Library evolution accepts the move only if the subclass keeps a redeclaration that forwards to the superclass. But a subclass cannot redeclare a direct member. |
| Change a direct property to `@objc dynamic`, for key-value observing | Fails to launch. | Fails to launch: Swift calls a `dynamic` property by message send, and the library no longer exports the property's native accessors. |
| Make a member with a common selector, such as `title`, direct | Also breaks ObjC source (*Source compatibility*). | No other effect. |

A new direct member, or a changed or removed `internal` direct member that is not `@usableFromInline`, does not affect clients built against the previous version.

Every ObjC client that calls a `public` direct member must use Clang 23 or later and `-fobjc-direct-precondition-thunk`. A Swift client needs no flag and no feature for a direct member declared in Swift, because it calls the member's native entry point. A Swift client of a direct method declared in ObjC must use the flag if the code that defines the method uses it. If that code does not use the flag, the client must not use it. This rule also applies to calls in inlined code, and these clients never need the feature (*Implications on adoption*).

For Swift clients, `@objcDirect` has the ABI effect of `final` on a `public` member that is not already `final`, in a class with library evolution. The attribute removes the member's dispatch thunk and method descriptor, and the class's method lookup function if the member was its last vtable entry. Without the attribute, the compiler adds them back. Each direction breaks clients, as with `final`. A direct designated initializer also loses its vtable entry, which exists also in a `final` class. The library's exported symbols then change, but no current client breaks.

For Swift clients, a new `@objcDirect` breaks API, because it prevents overrides, `AnyObject` lookup, and `#selector` and `#keyPath` references. A removed `@objcDirect` does not break API for Swift clients, because the change only removes limits. `@objcDirect` on a convenience initializer of an `open` class can break subclasses in other modules, because no subclass can redeclare a direct convenience initializer. For ObjC clients, a change to the attribute can break source, as the table shows. `swift-api-digester -abi` does not find most of the ABI breaks above, for Swift and ObjC clients, because it skips `@objc` declarations.
