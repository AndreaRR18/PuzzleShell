# PuzzleShell — Escape Game CLI

> A concurrency-first text-adventure engine in Swift 6.3.  
> Toolchain: Xcode 26.4 · Language mode: Swift 6.3 · Targets: macOS 14+, Linux  
> Dependencies: **zero third-party** — Foundation + stdlib + first-party macro target only.

---

## 1. Project at a Glance

| Field | Value |
|---|---|
| Author | Andrea Rinaldi |
| Spec | `EscapeGameCLI_Technical_Proposal_v2.docx` (v2.0.0) |
| Core idea | A small (5–6 room) escape game exercising actors, async/await, structured concurrency, macros, and property wrappers |
| Win condition | Declarative data rule, not hard-coded in a handler |
| Save format | Plain `Codable` JSON snapshot with schema versioning |

---

## 2. Module Structure

```
escape-game-cli/
├─ Package.swift                  // swift-tools-version: 6.3
├─ Sources/
│  ├─ EscapeEngine/               // PURE — no I/O, no actors. The testable core.
│  │  ├─ Model/                   // Entity, Component, GameEffect, Condition, WorldSnapshot
│  │  ├─ Rules/                   // RuleSet (pure turn resolver)
│  │  ├─ Parser/                  // tokenizer, vocabulary, scope resolver
│  │  └─ Events/                  // GameEvent, AsyncStream plumbing
│  ├─ EscapeRuntime/              // actors + shell: GameWorld, SaveStore, Console
│  ├─ EscapeMacros/               // compiler plugin: RoomMacro, ComponentStorageMacro
│  ├─ EscapeContent/              // the actual game world, authored via #Room / #Item
│  └─ escape-game-cli/            // @main executable (thin)
├─ Tests/
│  ├─ EngineTests/                // pure resolver + parser + effects
│  └─ RuntimeTests/               // ScriptedConsole playthroughs, save round-trips
├─ Saves/                         // runtime save files
└─ README.md
```

**Golden rule:** `EscapeEngine` must never import Foundation I/O or declare actors. If you find yourself writing `import Foundation` for file I/O, or `actor` in that module, stop — it belongs in `EscapeRuntime`.

---

## 3. Architecture Invariants

These are non-negotiable and must be preserved across the entire codebase:

### 3.1 Behaviour is data, not closures
`GameEffect` is a serialisable `enum` — never a closure. Every item interaction is a `[GameEffect]` list. The engine interprets it. This is the fix for the original v1 design's core flaw.

```swift
// CORRECT
effects: [.unlock("oakDoor"), .message("door.creaks"), .consume("brassKey")]

// NEVER DO THIS — closures are not Codable
useEffect: { state in ... }
```

### 3.2 One actor owns all mutable state
`GameWorld` is the only place the `WorldSnapshot` is mutated. No `inout` sprawl across subsystems.

```swift
actor GameWorld {
    private(set) var snapshot: WorldSnapshot
    func execute(_ command: Command) async -> TurnResult { ... }
}
```

### 3.3 Turn resolution is a pure function
`RuleSet.resolve(_:in:)` takes a snapshot and a command, returns a `TurnOutcome`. **No I/O. No side effects. No randomness unless seeded.** This is what makes the engine trivially testable.

### 3.4 Console is always injected
Never call `print()` or `readLine()` directly in engine or runtime code. Use the `Console` protocol.

```swift
protocol Console: Sendable {
    func readLine() async -> String?
    func render(_ event: GameEvent) async
}
```

### 3.5 Combine stays out of the core
`AsyncStream` is the event channel (cross-platform, Linux-compatible). Combine is only allowed in an `#if canImport(Combine)` block for a macOS-only SwiftUI inspector, never in engine or runtime.

---

## 4. Key Types

| Type | Module | Role |
|---|---|---|
| `EntityID` | EscapeEngine/Model | Stable `Hashable, Codable, Sendable` identifier |
| `Entity` | EscapeEngine/Model | ID + `ComponentSet` (rooms, items, player are all entities) |
| `Component` | EscapeEngine/Model | Protocol: `Codable, Sendable, Equatable` |
| `ComponentSet` | EscapeEngine/Model | Typed optional slots for every component kind |
| `GameEffect` | EscapeEngine/Model | Serialisable state-change description (replaces closures) |
| `Condition` | EscapeEngine/Model | Serialisable precondition tree |
| `WorldSnapshot` | EscapeEngine/Model | Entire mutable game state; what the actor owns + what is saved |
| `RuleSet` | EscapeEngine/Rules | Pure `(WorldSnapshot, Command) → TurnOutcome` resolver |
| `TurnOutcome` | EscapeEngine/Rules | `(snapshot: WorldSnapshot, events: [GameEvent], result: TurnResult)` |
| `GameWorld` | EscapeRuntime | Actor owning `WorldSnapshot`; sole mutator |
| `SaveStore` | EscapeRuntime | Actor handling atomic JSON save/load with migration |
| `Console` | EscapeRuntime | Protocol abstracting all I/O |
| `TerminalConsole` | EscapeRuntime | Live implementation (`print`/`readLine`) |
| `ScriptedConsole` | Tests | Test implementation: feeds canned input, captures output |
| `Parser` | EscapeEngine/Parser | 3-stage pipeline: tokenize → verb → scope resolution |
| `SaveMigrator` | EscapeRuntime | Upgrades old save schemas step-by-step |

---

## 5. Component Catalogue

```swift
struct Describable: Component { var name: String; var text: String }
struct Portable:    Component { var bulky: Bool = false }
struct Container:   Component { var open: Bool; var locked: Bool; var contents: Set<EntityID> }
struct Openable:    Component { var open: Bool }
struct Lockable:    Component { var locked: Bool; var keyID: EntityID? }
struct Exits:       Component { var byDirection: [Direction: Passage] }
```

Adding a new capability = adding a new `Component` type + a slot in `ComponentSet`. Never add new methods to `Entity`.

---

## 6. Parser Pipeline

Three stages — this is the fix for the original's naive string-split:

1. **Tokenize** — lowercase, strip articles (`a/an/the`), map synonyms (`g→go`)
2. **Verb resolve** — longest-match against the verb table
3. **Scope resolve** — match noun phrases to `EntityID`s reachable in the current room/inventory; disambiguate or ask

`ParseResult` is `.command(Command)`, `.needsClarification(prompt:options:)`, or `.failure(ParseFailure)`. All three are testable.

---

## 7. GameEffect Reference

```swift
enum GameEffect: Codable, Sendable, Equatable {
    case unlock(EntityID)
    case open(EntityID)
    case reveal(EntityID)
    case move(EntityID, to: EntityID)
    case consume(EntityID)
    case setFlag(String, Bool)
    case grant(EntityID)
    case message(LocalizedKey)
    case win(LocalizedKey)
    case requires(condition: Condition, then: [GameEffect], else: [GameEffect])
}
```

---

## 8. Macros (Phase 5)

| Macro | Kind | Purpose |
|---|---|---|
| `#Room(...)` | `@freestanding(expression)` | Validates room declarations (dangling exits) at compile time |
| `#Item(...)` | `@freestanding(expression)` | Item entity with validated component data |
| `@ComponentStorage` | `@attached(member)` | Generates typed accessors + `has<T>(_:)` on `ComponentSet` |
| `@Flag("key")` | property wrapper | Records flag mutations as `GameEffect.setFlag` automatically |
| `@Clamped(0...100)` | property wrapper | Validates authored numeric values |

**Macros are ergonomics, not correctness.** Every macro has a plain-Swift fallback. Ship Phases 1–4 first.

---

## 9. Save System

- Save = `JSONEncoder.pretty.encode(WorldSnapshot)` written atomically
- Load = `SaveMigrator.decode(data)` which reads `schemaVersion` first
- Current schema version tracked in `SaveMigrator.current`
- Migration: one function per version step (e.g., `migrateV1toV2`)
- Cross-platform paths: `#if os(macOS)` block inside `SaveStore`, not scattered around

---

## 10. Testing Strategy

All test targets use **Swift Testing** (`@Test`, `#expect`).

| Layer | Approach | Example |
|---|---|---|
| Turn resolver | Pure function, no mocks | `.use("brassKey", on: "oakDoor")` → locked==false + key consumed |
| Parser | Table of strings → `Command` | `"get the lamp"` → `.take(lamp)` |
| Scope/ambiguity | Crafted scopes | `"use key"` with two keys → `.needsClarification` |
| Effects | Apply list to snapshot | `[.grant(x)]` → x in inventory |
| Save/migrate | Round-trip + v1 fixture | `decode(v1Fixture)` → `schemaVersion == current` |
| Full playthrough | `ScriptedConsole` | Feed winning script → engine reaches `.won` |

**Coverage commitment:** >80% is the floor, not an aspiration. The pure core makes it achievable.

---

## 11. Development Phases

| Phase | Deliverable | Status |
|---|---|---|
| 1 — Core | Model types, `GameEffect`/`Condition`, pure `RuleSet` for move/take/look; unit tests | ⬜ Not started |
| 2 — Runtime | `GameWorld` actor, `AsyncStream` events, structured-concurrency loop, injectable `Console` | ⬜ Not started |
| 3 — Parser | 3-stage pipeline + scope resolver + clarification flow | ⬜ Not started |
| 4 — Persistence | `SaveStore` actor, schema versioning, migrator, atomic writes | ⬜ Not started |
| 5 — Macros | `EscapeMacros` plugin: `#Room`/`#Item`, `@ComponentStorage`; port content to DSL | ⬜ Not started |
| 6 — Content & polish | Full 5–6 room world, win rule as data, help, error copy | ⬜ Not started |

**Sequencing rule:** Do not start Phase 5 until Phases 1–4 are complete and the game is playable.

---

## 12. Conventions

### Naming
- Entity IDs: camelCase string literals (`"brassKey"`, `"oakDoor"`, `"library"`)
- Components: noun describing capability (`Portable`, `Lockable`, `Describable`)
- Effects: verb phrase (`unlock`, `consume`, `reveal`)
- Test fixtures: `Fixtures.<descriptiveName>` static properties

### File organisation
- One type per file (exceptions: small helper types in the same domain)
- Extensions in separate files named `Type+Purpose.swift`
- Test fixtures in `Tests/Shared/Fixtures.swift`

### Swift 6.3 requirements
- All model types: `Codable, Sendable, Equatable`
- All protocols crossing actor boundaries: `Sendable`
- Package.swift: `swift-tools-version: 6.3` + `SWIFT_VERSION = 6.3`
- Strict concurrency checking: enabled (this is what makes actor guarantees real)

---

## 13. What NOT to do

- Do **not** store closures in model types (they're not `Codable`)
- Do **not** call `print`/`readLine` outside `Console` implementations
- Do **not** import `Foundation` file I/O in `EscapeEngine`
- Do **not** use `inout` to thread game state through subsystems
- Do **not** add `import Combine` anywhere outside an `#if canImport(Combine)` guard
- Do **not** add third-party dependencies
- Do **not** start macros before the engine is working end-to-end

---

## 14. Swift Feature Map

| Feature | Where used | Why it earns its place |
|---|---|---|
| `actor` | `GameWorld`, `SaveStore`, `ScriptedConsole` | Single owner of mutable state → compile-time race freedom |
| `async/await` | `execute(_:)`, console I/O, autosave | Non-blocking loop; autosave doesn't stall input |
| Structured concurrency | `withTaskGroup` in `@main` | Renderer + input as coordinated child tasks, no leaks |
| `AsyncStream` | engine → renderer event channel | Cross-platform (works on Linux, unlike Combine) |
| `Sendable` | every model type + `RuleSet` | Safe to cross actor boundaries; enforced by compiler |
| Freestanding macro | `#Room`/`#Item` world DSL | Validates content at compile time |
| Attached macro | `@ComponentStorage` | Removes component-accessor boilerplate |
| Property wrapper | `@Flag`, `@Clamped` | Validation + auto-emitted effects |
| Combine | macOS-only SwiftUI inspector bridge (optional) | Kept out of core to preserve Linux build |
| Swift Testing | All test suites | `@Test`/`#expect` on the pure resolver |
