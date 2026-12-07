# AGENTS.md

Contributor guidance for `SwiftDemangle` (pure Swift port of `swift-demangle`, zero dependencies, Swift 6.0 strict concurrency, synced with `swift-6.4.2-RELEASE` and hardened in `6.4.3`).

## Build & Test

```bash
swift build
swift test
swift test --filter SwiftDemangleTests/testManglings
swift test --filter NominalOwnerTests
```

## Repository Layout

- `Sources/SwiftDemangle/Demangler/`: `String+Demangling.swift` (public API), `DemangleOptions.swift`, `Demangler*.swift` (modern `$s`/`$S`/`$e`/`_T0`), `OldDemangler*.swift` (legacy `_T`).
- `Sources/SwiftDemangle/Node/`: `Node.swift`, `Node+Kind.swift`, `Node+NominalOwner.swift`, `Node+TypeClassification.swift`, `NodePrinter*.swift`.
- `Sources/SwiftDemangle/Punycode/`, `Error/`, `Extensions/`: Punycode decoder, errors, internal helpers.
- `Tests/SwiftDemangleTests/`: Swift Testing suites and `Resources/*.txt` mangling fixtures.
- `docs/ai-reference.md`, `llms.txt`, `context7.json`, `skills/swiftdemangle/SKILL.md`: AI usage documentation.

## Rules & Conventions

- Keep Swift 6 strict concurrency (`swiftLanguageModes: [.v6]`) warning- and error-free; keep source files under 500 lines.
- Preserve existing public API stability and `.spi.yml` DocC configuration (`documentation_targets: [SwiftDemangle]`).
- **Do NOT edit upstream test fixtures** (`Tests/SwiftDemangleTests/Resources/manglings.txt`, `simplified-manglings.txt`, `manglings-with-clang-types.txt`) unless syncing with a new upstream Swift release tag. Add custom test pairs to `experimental-manglings.txt` or unit test files.
- **Upstream porting checklist:** When adding a new `Node.Kind` or demangling rule from `swiftlang/swift` (`lib/Demangling`), also check `isSimpleType` (`Node+SimpleType.swift`), `contexts` (`Node+KindClassification.swift`), `nodeConsumesGenericArgs` (`Demangler+NodeStack.swift`), and `Node+NominalOwner.swift` (switches with `default:` will not warn on missing kinds).
- Do not port Xcode-only private manglings absent from open-source `swift-*-RELEASE` tags (e.g. `Md`, `MR`).
- Record upstream sync changes in `Diff.md` and `README.md`. See `CLAUDE.md` for full release-sync details.
