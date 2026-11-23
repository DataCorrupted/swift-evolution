## Implications on adoption

**ObjC callers of a direct member need Clang's precondition-thunk ABI** ([LLVM RFC][llvm-rfc]): the flag `-fobjc-direct-precondition-thunk` ([#170616][pr16]) and the thunk generation that it enables ([#170618][pr18]). Clang 23 is the first release that implements the ABI. No released Apple toolchain implements it now.

**Direct members need no new runtime support.** The code that Swift and Clang emit for direct members calls only runtime functions that already exist.

**The flag is a build-wide setting**, for Swift modules and for ObjC (*Linking and visibility*). Before you use `@objcDirect`:

1. Use Clang 23 or later for ObjC, and a Swift compiler whose Clang also implements the precondition-thunk ABI.
2. Build every ObjC translation unit that defines or calls a direct method with `-fobjc-direct-precondition-thunk`, also in prebuilt static libraries. A SwiftPM target can pass the flag only through `unsafeFlags`. SwiftPM rejects `unsafeFlags` in a package that another package uses as a versioned dependency.
3. Pass `-Xcc -fobjc-direct-precondition-thunk` to every Swift module that calls an `objc_direct` method whose definition uses the precondition-thunk ABI (*Linking and visibility*). Also pass it to every client of a binary framework whose `@inlinable` code calls one. Pass `-enable-experimental-feature ObjCDirect` only to a Swift module that writes `@objcDirect`. For a module with the flag alone, also pass `-Wwarning ObjCDirect` to enable the `ObjCDirect` warnings (*Uses that need the ObjC runtime (2b)*).
4. For the ObjC code of a framework, static library or SwiftPM library target, generate a second header with `-emit-clang-header-min-access internal`. Use a separate compiler run in `-emit-module` mode, with a temporary `-emit-module-path`. Import the second header in the ObjC code, not the public one. Or declare by hand, as `objc_direct` methods in a private header's category, the non-public direct members that this code calls.
5. Give each class with direct members a unique, prefixed `@objc(Name)` before its first release. A later `@objc(Name)` breaks ObjC clients (*ABI compatibility*). A later `@objc(Name)` also changes the class's runtime name, which `NSStringFromClass` returns and keyed archives store.
6. Keep each member with a common selector, such as `count`, `name` or `title`, plain (*Source compatibility*). Or give the member a new `@objc(name)` before its first release.
7. Examine what the compilers cannot diagnose, such as `respondsToSelector:` checks, string keys, SDKs that swizzle, and mocks and proxies (*Appendix: violations that the compilers cannot diagnose*).

When Clang makes the flag the default, the build-wide limit no longer applies to code built after that (*ABI compatibility*).

**`@objcDirect` follows Clang's default.** `@objcDirect` needs the experimental feature `ObjCDirect`, which release compilers accept, until Clang makes the precondition-thunk ABI its default. We intend to propose this change, preferably for LLVM 24 or 25. A change of Clang's default ABI changes no Swift source, with or without the feature, because Swift's calls to ObjC direct methods follow Clang's ABI. After this change, `@objcDirect` becomes an opt-in language feature, and later this language feature is on by default.

**`@objcDirect` is a contract** that no code uses the member dynamically. Swift rejects the uses listed under *Uses that need the ObjC runtime (2b)* in *Semantics*. In ObjC, Clang rejects these four cases:

* a direct call on an `id` or `super` receiver, or on a `Class` receiver other than `self` under ARC
* an `@selector` expression for a selector that only direct methods declare
* a subclass method that overrides a direct method
* an explicitly declared method, in the class or one of its categories, that has the same selector as a direct method

Clang does not reject a direct method whose selector matches a property accessor's. The compilers reject no other violations. *Appendix: violations that the compilers cannot diagnose* lists common violations.

**Initializers need a plan.** For a header whose class Swift code can subclass, keep the designated initializers out of `objc_direct` and `objc_direct_members`, and mark all of them `NS_DESIGNATED_INITIALIZER`. Make each direct initializer a convenience initializer that delegates through `self` to one of them. If the class has a direct designated initializer, each Swift subclass that declares a stored property or a designated initializer gets a staged warning, and Clang rejects each generated header that declares this subclass (*Initializers* in *Semantics*).

**Availability needs care.** Clang never weak-links a direct symbol, even when the method or its class is available only on an OS newer than the caller's deployment target. As a result, ObjC callers fail to load on an older OS without the symbol, even when every call is inside an `@available` check. Swift callers of a direct method declared in ObjC (`@objc @implementation` included) also fail, because Clang also emits these calls. Swift callers of a direct member declared in Swift call its native entry point, which the linker weak-links as normal.

If a client links against a library with `-weak_framework` or `-weak-l`, its references to the direct symbols of the library also become weak. But every symbol from that library then becomes weak-linked. Some libraries ship separately from their clients, such as an OS library. Until Clang emits weak references to direct symbols, the availability-gated public API of these libraries is better not direct (*Code generation in Clang* in *Future directions*). The same applies to the members of an availability-gated class.

**Direct class methods still send a message.** A caller of a direct class method first makes sure that the class is realized. Clang does this today with a message send on every call. As a result, a direct class method saves only its metadata. With many call sites, the method can cost more size than it saves. A class member that many sites call, such as a singleton accessor, is usually better plain. Direct instance members do not have this message send.

**Members with hidden entry points save the most size.** An `internal` or `package` direct member saves its metadata. An optimized link removes the direct entry point of an `internal` direct member that no ObjC code calls. If no code calls an `internal` direct member, an optimized link also removes its native entry point. A `package` or `@usableFromInline` direct member keeps its native entry point, which the module exports. The module exports a `public` direct member. In a stripped executable, only the member's export-trie entry stays. As a result, the member still saves size, but less than an `internal` member. In a dynamic library, the member's export-trie and symbol-table entries can be larger than the metadata that it saves. Also, each ObjC client that calls this member gets import entries and precondition thunks for these calls.
