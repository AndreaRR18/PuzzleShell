---
name: swift-consistency
description: >
  Use this skill before writing any new Swift file, reviewing existing code, or
  making structural decisions about types, modules, or naming in this project.
  Triggers on: "add a new type", "create a file", "how should I name this",
  "which module does this belong in", "is this consistent with the codebase",
  "review this code for consistency", or any time you're unsure where new code
  goes. Contains the exact naming, file organisation, module boundary, and
  coding style rules for PuzzleShell.
---

# Swift Consistency Guide — PuzzleShell

This skill enforces consistency across the PuzzleShell codebase. Read before
writing any new file or type.

---

## Module Boundary Rules (Strict)

```
EscapeEngine    — pure Swift, no I/O, no actors, no Foundation file ops
EscapeRuntime   — actors, async shell, Console, SaveStore
EscapeMacros    — compiler plugin only; no game logic
EscapeContent   — content data only; no logic
Tests           — imports Testing; uses ScriptedConsole from EscapeRuntime
```

**Rule: if you need to `import Foundation` for file I/O, you're in EscapeRuntime, not EscapeEngine.**

**Rule: if you're declaring an `actor`, you're in EscapeRuntime (or Tests), never EscapeEngine.**

**Rule: all `GameEffect`, `Condition`, `Component`, `Entity`, `WorldSnapshot` types live in EscapeEngine/Model.**

---

## File Naming

| Content | Convention | Example |
|---|---|---|
| Primary type declaration | `TypeName.swift` | `GameEffect.swift` |
| Extension with focused purpose | `TypeName+Purpose.swift` | `Entity+ComponentAccess.swift` |
| Protocol | `ProtocolName.swift` | `Console.swift` |
| Protocol conformance in extension | `TypeName+ProtocolName.swift` | `TerminalConsole+Console.swift` |
| Test file | `TypeNameTests.swift` | `RuleSetTests.swift` |
| Test fixtures | `Fixtures.swift` | in `Tests/Shared/` |
| Macro implementation | `MacroNameMacro.swift` | `RoomMacro.swift` |

One type per file. Small tightly-coupled helpers (< 20 lines, purely internal) may
live in the same file as their owner. Everything else gets its own file.

---

## Naming Conventions

### Types
```swift
// Entity IDs — camelCase string literals, no spaces, descriptive
EntityID(raw: "brassKey")
EntityID(raw: "oakDoor")
EntityID(raw: "library")

// Components — noun describing the capability, not the entity
Describable   // ✓ (not "HasDescription")
Portable      // ✓ (not "CanBeTaken")
Lockable      // ✓ (not "IsLockable")

// Effects — verb phrase
GameEffect.unlock(id)    // ✓
GameEffect.consume(id)   // ✓

// Errors — noun + "Error" suffix
SaveError.unsupportedVersion
ParseFailure.cantSee
```

### Functions and properties
```swift
// Pure resolver functions — verb + noun
func resolveMove(_ direction: Direction, _ state: WorldSnapshot) -> TurnOutcome
func resolveTake(_ ref: EntityRef, _ state: WorldSnapshot) -> TurnOutcome

// Actor methods — imperative verb
func execute(_ command: Command) async -> TurnResult
func save(_ snapshot: WorldSnapshot) async throws

// Computed properties — noun or adjective
var isLocked: Bool
var visibleEntities: [Entity]
```

### Tests
```swift
// Test names — describe the behaviour being verified
@Test func unlockingDoorConsumesKey() { ... }
@Test func takingPortableItemAddsToInventory() { ... }
@Test func parsingAmbiguousNounRequestsClarification() { ... }

// Fixture names — Fixtures.<descriptiveScenario>
Fixtures.libraryWithLockedDoor
Fixtures.emptyRoom
Fixtures.playerHoldingBrassKey
```

---

## Type Conformances — Required on Every Model Type

Every type in `EscapeEngine/Model` must conform to:
```swift
Codable    // for save/load
Sendable   // for safe actor-boundary crossing
Equatable  // for test assertions and diffing
```

For `Component` types, these are already implied by the `Component` protocol.
For everything else, add them explicitly.

---

## Actor Isolation Rules

```swift
// ✓ CORRECT: actor owns mutable state
actor GameWorld {
    private(set) var snapshot: WorldSnapshot
    func execute(_ command: Command) async -> TurnResult { ... }
}

// ✗ WRONG: structs mutated via inout across subsystems
func handleTake(_ ref: EntityRef, state: inout WorldSnapshot) { ... }

// ✓ CORRECT: pure function takes snapshot by value, returns new snapshot
func resolveTake(_ ref: EntityRef, _ state: WorldSnapshot) -> TurnOutcome { ... }
```

Never add `nonisolated` to an actor method that accesses the actor's state.
Never use `Task.detached` — all tasks must be structured (child of a `TaskGroup`).

---

## Console / I/O Rules

```swift
// ✗ NEVER in EscapeEngine or EscapeRuntime logic
print("You can't go that way.")
let input = readLine()

// ✓ ALWAYS via Console protocol
await console.render(.blocked("You can't go that way."))
let input = await console.readLine()
```

---

## GameEffect Usage

```swift
// ✓ CORRECT: effects as data in an array
Interaction(
    verb: .use, target: "brassKey",
    effects: [
        .requires(condition: .inRoom("oakDoor"),
                  then: [.unlock("oakDoor"), .message("door.unlocks"), .consume("brassKey")],
                  else: [.message("key.nothingHere")])
    ]
)

// ✗ NEVER: closure as effect
Item(useEffect: { state in
    state.entities["oakDoor"]?.components.lockable?.locked = false
    return .ok("Door unlocks.")
})
```

---

## Error Handling

- `SaveStore` throws `SaveError` — always a typed error, never `Error` directly
- `Parser` returns `ParseResult` — a result type, not throws
- `RuleSet.resolve` never throws — it returns a `TurnResult` with `.blocked(reason)` for invalid commands
- Only cross system-boundary calls (file I/O, console I/O) may throw

---

## Combine Guard

```swift
// The ONLY acceptable Combine import
#if canImport(Combine)
import Combine
// ...macOS-only inspector code...
#endif

// Never at the top level of any file that EscapeEngine or EscapeRuntime depends on
```

---

## Codable JSON Keys

Use the default synthesised keys (camelCase). If you need custom keys, add a
`CodingKeys` enum — do not use `keyEncodingStrategy` on the encoder as it creates
invisible coupling.

```swift
// ✓ Explicit if custom keys needed
enum CodingKeys: String, CodingKey {
    case playerLocation = "location"
}

// ✗ Avoid — makes schema implicit
JSONEncoder().keyEncodingStrategy = .convertToSnakeCase
```

---

## Documentation Comments

Write a doc comment only when the **why** is non-obvious. One line max.
Never explain what the function name already says.

```swift
// ✓ Worth documenting — the invariant is surprising
/// Always returns a new snapshot; never mutates in place. Safe to call concurrently.
func resolve(_ command: Command, in state: WorldSnapshot) -> TurnOutcome

// ✗ Noise — the name says it
/// Resolves a move command.
func resolveMove(_ dir: Direction, _ state: WorldSnapshot) -> TurnOutcome
```
