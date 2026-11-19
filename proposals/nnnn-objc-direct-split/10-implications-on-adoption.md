## Implications on adoption

**ObjC callers of a direct member need Clang's precondition-thunk ABI** ([LLVM RFC][llvm-rfc]): the flag `-fobjc-direct-precondition-thunk` ([#170616][pr16]) and the thunk generation that it enables ([#170618][pr18]). Clang 23 is the first release that implements the ABI. No released Apple toolchain implements it now.

**The flag is a build-wide setting**, for Swift modules and for ObjC (*Linking and visibility*). Before you use `@objcDirect`:

1. Use Clang 23 or later for ObjC, and a Swift compiler whose Clang also implements the precondition-thunk ABI.
2. Build every ObjC translation unit that defines or calls a direct method with `-fobjc-direct-precondition-thunk`, also in prebuilt static libraries. A SwiftPM target can pass the flag only through `unsafeFlags`.
3. Pass `-Xcc -fobjc-direct-precondition-thunk` to every Swift module that calls an `objc_direct` method whose definition uses the flag. Also pass it to every client of a binary framework whose `@inlinable` code calls one. Only a module that writes `@objcDirect` needs the feature. For a module built with the flag alone, the recommended setting also includes `-Wwarning ObjCDirect`, which enables the warnings that *Source compatibility* lists.
4. For the ObjC code of a framework, static library or SwiftPM library target, generate a second header with `-emit-clang-header-min-access internal`. Use a separate compiler run, and import this header there, not the public one. Or declare by hand, as `objc_direct` methods in a private header's category, the non-public direct members that this code calls. Build tools do not generate the second header now (*Linking and visibility*).
5. Examine what the compilers cannot diagnose, such as `respondsToSelector:` checks, string keys, SDKs that swizzle, and mocks and proxies (*Appendix: violations that the compilers cannot diagnose*).

When Clang makes the flag the default, the build-wide limit no longer applies to code built after that. But prebuilt libraries compiled without the flag still need a rebuild.

**`@objcDirect` follows Clang's default.** `@objcDirect` needs the experimental feature `ObjCDirect`, which release compilers accept, until Clang makes the precondition-thunk ABI its default. We intend to propose this change, preferably for LLVM 24 or 25. This change in Clang changes no Swift source, with or without the feature, because Swift's calls to direct methods declared in ObjC follow Clang's ABI. After this change, `@objcDirect` becomes an opt-in language feature, and later this language feature is on by default. The rejections that *Source compatibility* lists for members declared `objc_direct` in ObjC are warnings until the next language mode or `-Werror ObjCDirect` makes them errors.

**`@objcDirect` is a contract** that no code uses the member dynamically. Swift rejects the uses listed under *Uses that need the ObjC runtime (2b)* in *Semantics*. Swift also warns about a `Selector("…")` that names a selector that only direct members declare. In ObjC, Clang rejects these four cases:

* a direct call on an `id` or `super` receiver, or on a `Class` receiver other than `self` under ARC
* an `@selector` expression for a selector that only direct methods declare
* a subclass method that overrides a direct method
* an explicitly declared method, in the class or one of its categories, that has the same selector as a direct method

Clang does not reject a direct method whose selector matches a property accessor's. The compilers reject no other violations. *Appendix: violations that the compilers cannot diagnose* lists common violations.

**Initializers need a plan.** For a header whose class Swift code can subclass, the recommended plan has three parts. Keep the designated initializers out of `objc_direct` and `objc_direct_members`, and mark all of them `NS_DESIGNATED_INITIALIZER`. Make each direct initializer a convenience initializer that delegates through `self` to one of them. Without this plan, Swift code cannot subclass the class (*Initializers* in *Semantics*). For an `@objc @implementation` of the class, the header declares the direct initializers in a category that ObjC implements (*`@objc @implementation`* in *Semantics*).

**Availability needs care.** Clang never weak-links a `]D` symbol, even when the method or its class is available only on an OS newer than the caller's deployment target. As a result, ObjC callers fail to load on an older OS without the symbol, even when every call is inside an `@available` check. Swift callers of a direct method declared in ObjC (`@objc @implementation` included) also fail, because Clang also emits these calls. Swift callers of a direct member declared in Swift call its native entry point, which is weak-linked as normal.

If a client links against a library with `-weak_framework` or `-weak-l`, its `]D` references to the library also become weak. The cost is that every symbol from that library becomes weak-linked. Some libraries ship separately from their clients, such as an OS library. Until Clang emits weak references to `]D` symbols, the availability-gated public API of these libraries is better not direct (*Code generation in Clang* in *Future directions*). The same applies to the members of an availability-gated class.

**Direct class methods still send a message.** A caller of a direct class method first makes sure that the class is realized. Clang does this today with a message send on every call. As a result, a direct class method saves only its metadata. With many call sites, the method can cost more size than it saves. A class member that many sites call, such as a singleton accessor, is usually better plain. Direct instance members do not have this message send.

**Members with hidden entry points save the most size.** An `internal` or `package` direct member saves its metadata. If no code calls the member, an optimized build linked with `-dead_strip` removes its direct entry point. If no Swift code calls an `internal` direct member either, the link also removes its native entry point. A `package` or `@usableFromInline` direct member keeps its native entry point, which is exported. A `public` direct member is exported. In a stripped executable, only the member's export-trie entry stays. As a result, the member still saves size, but less than an `internal` member. In a dynamic library, the member's export-trie and symbol-table entries can be larger than the metadata that it saves. Also, each ObjC client that calls this member gets import entries and precondition thunks for these calls.
