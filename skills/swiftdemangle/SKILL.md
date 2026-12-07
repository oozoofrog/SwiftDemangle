---
name: swiftdemangle
description: Use SwiftDemangle in Swift projects to demangle Swift symbols ($s, _$s, $S, _T0, $e, _T), configure DemangleOptions, traverse read-only Node syntax trees, classify symbolKind, or resolve nominalOwner types safely under Swift 6 strict concurrency. Use when integrating or calling the SwiftDemangle package; skip for invoking the xcrun swift-demangle CLI tool directly.
---

# SwiftDemangle

Pure Swift symbol demangling library (zero external dependencies, Swift 6.0+, macOS 14+, iOS 16+, synced with Swift 6.4.2 demangler and hardened in 6.4.3).

## Installation

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/oozoofrog/SwiftDemangle", from: "6.4.3")
]
```

Add `.product(name: "SwiftDemangle", package: "SwiftDemangle")` to your target dependencies, then `import SwiftDemangle`.

## Quick Usage

### Demangle Symbols & Text

```swift
import SwiftDemangle

// Non-throwing default demangling (returns original string unchanged on failure)
let readable = "$ss6SimpleHr".demangled
// "protocol descriptor runtime record for Swift.Simple"

// Multiple symbols embedded in text (whitespace and <>;: act as separators)
let logLine = "see _TtSi and $sSiD".demangled
// "see Swift.Int and Swift.Int"

// Custom DemangleOptions (OptionSet, Sendable)
let compact = try "$s6Widget7ManagerC9operationyyF".demangling(.simplifiedOptions)
let custom = try symbol.demangling(
    DemangleOptions.defaultOptions.subtracting([.displayStdlibModule])
)
```

### Inspect AST (`Node`), `nominalOwner`, and `symbolKind`

```swift
// Read-only AST traversal (single symbol; returns nil if invalid or too deep)
if let root = "$s6Widget7ManagerC9operationyyF".node {
    print(root.kind)                      // .Global
    print(root.children.map(\.kind))      // [.Function]
    print(root.debugDescription)          // indented tree
}

// Owning nominal type (.Class, .Structure, .Enum, .Protocol, .OtherNominalType)
let owner = "$s6Widget7ManagerC9operationyyF".nominalOwner
owner?.kind == .Class                     // true
owner?.children.map(\.text)               // ["Widget", "Manager"]

// Semantic symbol kind (unwraps .Global, .TypeMangling, .Type)
let kind = "$s6Widget9operationyyF".symbolKind // .Function
```

## Key Rules & Gotchas

- **Deprecated API:** Never use `demangling(_:printDebugInformation:)`; use `demangling(_:)`.
- **Swift 6 Concurrency:** `DemangleOptions` and `Node.Kind` are `Sendable`, but `Node` is a non-`Sendable` final class. Extract `String`, `Node.Kind`, or `UInt64` values before crossing actor/task boundaries.
- **`nominalOwner` returns `nil`** for module-level declarations, unresolved symbolic references, and unsupported/ambiguous wrappers (protocol witness thunks, vtable thunks, reabstraction thunks).
- **Single-symbol vs text APIs:** `demangled` and `demangling(_:)` replace symbols inside arbitrary text (and handle leading `s`/`S` without `$` when valid), while `node`, `nominalOwner`, and `symbolKind` expect a single symbol.
- **Hardening limits:** Malformed symbols and trees deeper than 256 levels (64 for legacy `_T`) return unchanged (`node == nil`) without trapping. In Debug builds, demangle adversarial inputs on a thread with a larger stack.

## Further Reading

- Full API & options reference: `docs/ai-reference.md`
- Compact index for LLMs: `llms.txt`
