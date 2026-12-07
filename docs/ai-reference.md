# SwiftDemangle AI Reference

Pure Swift reimplementation of the Swift compiler's `swift-demangle` with zero external dependencies. Release `6.4.3` follows the Swift `6.4.2` demangler and adds hardening for malformed and untrusted input.

## Requirements & Installation

- **Swift tools / language mode:** Swift 6.0+ (`swiftLanguageModes: [.v6]`)
- **Platforms:** macOS 14+, iOS 16+
- **Product:** Dynamic library `SwiftDemangle` (module name: `SwiftDemangle`)
- **External dependencies:** None

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/oozoofrog/SwiftDemangle", from: "6.4.3")
],
targets: [
    .target(
        name: "YourTarget",
        dependencies: [
            .product(name: "SwiftDemangle", package: "SwiftDemangle")
        ]
    )
]
```

```swift
import SwiftDemangle
```

---

## Core `String` API

Defined in `Sources/SwiftDemangle/Demangler/String+Demangling.swift`.

| Member | Type / Signature | Behavior |
| --- | --- | --- |
| `demangled` | `var demangled: String` | Demangles with `.defaultOptions`. Returns `self` unchanged if demangling fails or throws. |
| `demangling(_:)` | `func demangling(_ options: DemangleOptions) throws -> String` | Replaces every mangled symbol token in the string using `options`. Non-symbol text is preserved. |
| `node` | `var node: Node?` | Parses the symbol into a read-only `Node` syntax tree. Returns `nil` if invalid or deeper than the depth limit. |
| `nominalOwner` | `var nominalOwner: Node?` | Returns the innermost nominal type declaration node owning this symbol, or `nil` when not applicable. |
| `symbolKind` | `var symbolKind: Node.Kind?` | Returns the semantic `Node.Kind` after unwrapping `.Global` (skipping function attributes), `.TypeMangling`, and `.Type`. Returns `nil` for non-Swift symbols. |

> **Deprecated API:** `func demangling(_ options: DemangleOptions, printDebugInformation: Bool) throws -> String` is deprecated because `printDebugInformation` has no effect. Always call `demangling(_:)` instead.

### Basic Demangling Examples

```swift
import SwiftDemangle

// Default demangling (non-throwing; returns original string on failure)
"_TtBv4Bf16_".demangled
// "Builtin.Vec4xFPIEEE16"

"$ss6SimpleHr".demangled
// "protocol descriptor runtime record for Swift.Simple"

// Embedded symbols inside log or description text are replaced token-by-token
"see _TtSi and $sSiD".demangled
// "see Swift.Int and Swift.Int"

// Missing leading `$` on `s`/`S` is handled only if the leading token demangles
"s4main3fooyyF".demangled   // "main.foo() -> ()"
"sorted".demangled          // "sorted"

// Custom options
let simplified = try "$s6Widget7ManagerC9operationyyF".demangling(.simplifiedOptions)
```

Token boundaries for multi-symbol strings are whitespace (` `, `\n`, `\r`, `\t`) and punctuation `<`, `>`, `;`, `:`.

---

## `DemangleOptions`

Defined in `Sources/SwiftDemangle/Demangler/DemangleOptions.swift`.

```swift
public struct DemangleOptions: OptionSet, Sendable
```

### Presets

- `DemangleOptions.defaultOptions` — Full compiler-style output matching `swift-demangle` defaults (`synthesizeSugarOnTypes`, `qualifyEntities`, `displayExtensionContexts`, `displayUnmangledSuffix`, `displayModuleNames`, `displayGenericSpecializations`, `displayProtocolConformances`, `displayWhereClauses`, `displayEntityTypes`, `displayLocalNameContexts`, `showPrivateDiscriminators`, `showFunctionArgumentTypes`, `displayDebuggerGeneratedModule`, `displayStdlibModule`, `displayObjCModule`, `showAsyncResumePartial`).
- `DemangleOptions.simplifiedOptions` — Compact human-readable output (`synthesizeSugarOnTypes`, `qualifyEntities`, `displayLocalNameContexts`, `shortenPartialApply`, `shortenThunk`, `shortenValueWitness`, `shortenArchetype`, `displayDebuggerGeneratedModule`, `displayStdlibModule`, `displayObjCModule`).

### Individual Flags

| Flag | Purpose |
| --- | --- |
| `.synthesizeSugarOnTypes` | Print sugared types (`[T]`, `T?`, `[K: V]`) instead of nominal forms |
| `.qualifyEntities` | Qualify nested declarations with their enclosing context |
| `.displayExtensionContexts` | Include extension context blocks |
| `.displayUnmangledSuffix` | Include unmangled trailing suffixes |
| `.displayModuleNames` | Include module name prefixes |
| `.displayGenericSpecializations` | Display generic specialization prefixes |
| `.displayProtocolConformances` | Display protocol conformance qualifiers |
| `.displayWhereClauses` | Display generic `where` clauses |
| `.displayEntityTypes` | Include type signatures of declarations |
| `.displayLocalNameContexts` | Include local context names |
| `.shortenPartialApply` | Shorten partial apply forwarder descriptions |
| `.shortenThunk` | Shorten thunk descriptions |
| `.shortenValueWitness` | Shorten value witness descriptions |
| `.shortenArchetype` | Shorten archetype descriptions |
| `.showPrivateDiscriminators` | Show fileprivate/private discriminators |
| `.showFunctionArgumentTypes` | Include argument type lists in function signatures |
| `.displayDebuggerGeneratedModule` | Show `__lldb_expr_*` debugger module names |
| `.displayStdlibModule` | Show `Swift.` prefix for stdlib types |
| `.displayObjCModule` | Show `__C.` / Objective-C module prefixes |
| `.printForTypeName` | Format output suitable for type-name printing |
| `.showAsyncResumePartial` | Display async resume partial function annotations |

### Custom Options Example

```swift
let options = DemangleOptions.defaultOptions
    .subtracting([.displayStdlibModule, .showPrivateDiscriminators])
let output = try symbol.demangling(options)
```

---

## AST Inspection (`Node` & `Node.Kind`)

Defined in `Sources/SwiftDemangle/Node/Node.swift`, `Node+Kind.swift`, `Node+Payload.swift`, and `Node+Debugging.swift`.

```swift
public final class Node: CustomDebugStringConvertible {
    public private(set) var kind: Node.Kind
    public var children: [Node]   // returns a copy; mutating it does not mutate the tree
    public var text: String       // "" when node has no text payload
    public var index: UInt64?     // nil when node has no numeric payload
    public var debugDescription: String
    public func dump()
}
```

`Node.Kind` is `public enum Kind: String, Equatable, Sendable` (380 cases covering Swift 6.4.2 mangling nodes) and provides a convenience helper:

```swift
if node.kind.in(.Class, .Structure, .Enum) {
    // ...
}
```

### Read-Only Traversal Example

```swift
import SwiftDemangle

if let root = "$s6Widget7ManagerC9operationyyF".node {
    // root.kind == .Global
    // root.children.map(\.kind) == [.Function]
    if let function = root.children.first {
        // function.children.map(\.kind) == [.Class, .Identifier, .Type]
        // function.children.map(\.text) == ["", "operation", ""]
    }
}

// Numeric payload example (closure index)
if let closure = "$s6Widget7ManagerC9operationyyFyycfU_".node?.children.first {
    // closure.kind == .ExplicitClosure
    // closure.children.map(\.kind) == [.Function, .Number, .Type]
    // closure.children.map(\.index) == [nil, 0, nil]
}
```

---

## Nominal Owner & Symbol Kind

### `String.nominalOwner`

Returns the innermost nominal declaration `Node` whose `kind` is one of `.Class`, `.Structure`, `.Enum`, `.Protocol`, or `.OtherNominalType`.

- **Supported:** nominal declarations themselves, bound generics (returns the nominal declaration, not a generic argument), members/methods/properties/subscripts/initializers/deinitializers/accessors/closures, extension members (returns the extended type), partial apply forwarders, dispatch/curry thunks, method/property descriptors, field offsets, type metadata, metaclass, value witness tables, and reflection/nominal/protocol descriptors.
- **Returns `nil` for:** module-level declarations, invalid symbols, unresolved symbolic references, and unsupported or ambiguous wrappers (such as protocol witness thunks, vtable thunks, and reabstraction thunks). Parameter, return, and conformance types are never searched as a fallback.

```swift
let owner = "$s6Widget7ManagerC9operationyyF".nominalOwner
owner?.kind == .Class        // true
owner?.children.map(\.text)  // ["Widget", "Manager"]
```

### `String.symbolKind`

Unwraps `.Global` (skipping function attributes such as specializations, ObjC attributes, or async pointers), `.TypeMangling`, and `.Type` nodes to return the underlying `Node.Kind?`.

```swift
"_$s6Widget0A12KitExtensionVACycfc".symbolKind  // .Constructor
"$s6Widget9operationyyF".symbolKind            // .Function
"$s6Widget7ManagerC".symbolKind                // .Class
"$s7SwiftUI4ViewP".symbolKind                  // .Protocol
"__mh_execute_header".symbolKind               // nil
```

---

## Supported Mangling Prefixes

From `Sources/SwiftDemangle/Demangler/Mangling.swift`:

- **Modern (`Demangler`):** `$s`, `_$s` (Swift 5+), `$S`, `_$S` (Swift 4.x), `_T0` (Swift 4), `$e`, `_$e` (Embedded Swift), `@__swiftmacro_` (macro filenames)
- **Legacy (`OldDemangler`):** `_T`
- **Prefixless leading token (`String.demangled` / `String.demangling(_:)`):** strings starting with `s` or `S` are tested with a leading `$`, which is kept only if the leading token demangles under the requested options.

---

## Hardening & Safety Limits

- **No traps on malformed input:** Truncated symbols, overflowing integer encodings, thunks missing children, and invalid Punycode code points return unchanged (or `nil` for `node` / `nominalOwner` / `symbolKind`).
- **Tree depth limits:** Trees deeper than **256** levels (`Node.maxDepth`) — or **64** nested types for legacy `_T` manglings — are rejected and returned unchanged (`node` returns `nil`).
- **Nested symbol limit:** Constant-propagated symbols embedded inside function signature specializations are demangled up to **8** levels deep; deeper ones print their raw mangled text.
- **Stack budget:** Optimized (`-c release`) builds stay within a 512 KB thread stack. Debug builds use substantially more stack per level; use a larger thread stack when demangling adversarial inputs in debug mode.

---

## Swift 6 Concurrency & Error Handling

- **Sendability:**
  - `DemangleOptions`: `Sendable`
  - `Node.Kind`: `Sendable`
  - `Node`: **not** `Sendable` (`public final class`). Traverse `Node` synchronously on the caller's isolation domain and pass extracted `String`, `Node.Kind`, or `UInt64` values across actor/task boundaries.
- **Error types:**
  - `SwiftDemangleError`: `.oldDemanglerError(description:nodeDebugDescription:)`, `.newDemanglerError(description:nodeDebugDescription:)`, `.nodePrinterError(description:nodeDebugDescription:)`
  - `PrintingError`: `.shouldBeHandleInPrintSpecializationPrefix`, `.unexpectedCaseNonDifferentiable`
  - Note: `String.demangled` catches errors and returns `self`; `String.demangling(_:)` propagates errors thrown by `NodePrinter` when printing fails unexpectedly.

---

## Common Pitfalls

1. **Calling deprecated `demangling(_:printDebugInformation:)`** — Use `demangling(_:)` instead.
2. **Sending `Node` across concurrency boundaries** — `Node` is not `Sendable`; extract `kind`, `text`, `index`, or `demangled` strings first.
3. **Expecting `nominalOwner` on every Swift symbol** — Module-level functions, protocol witness thunks, and reabstraction thunks intentionally return `nil`.
4. **Assuming `node` handles multi-symbol prose** — `String.demangled` and `String.demangling(_:)` scan and replace symbols inside arbitrary text, whereas `String.node`, `String.nominalOwner`, and `String.symbolKind` parse the entire string as a single symbol.
