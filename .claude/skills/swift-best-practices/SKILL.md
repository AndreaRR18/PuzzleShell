---
name: swift-best-practices
description: >
  Use this skill when writing any Swift 6.3 code in this project. Covers
  idiomatic Swift patterns, concurrency correctness, value-type design, error
  handling, and common pitfalls. Trigger on: "how do I write this in Swift",
  "is this idiomatic", "best way to handle this", "concurrency question",
  "Sendable warning", "actor isolation error", "property wrapper question",
  "macro question", or any general Swift design question during development.
---

# Swift 6.3 Best Practices — PuzzleShell

---

## Value Types First

Prefer `struct` over `class`. Reserve `class` (or `actor`) for:
- Types that need identity (actors, `@Observable` view models)
- Types shared across actor boundaries that need reference semantics

```swift
// ✓ Value types for model data
struct WorldSnapshot: Codable, Sendable, Equatable { ... }
struct Entity: Codable, Sendable, Identifiable { ... }

// ✓ Actor for shared mutable state
actor GameWorld { ... }

// ✗ Class for data that's just passed around
class WorldSnapshot { ... }  // wrong — copies would share mutation
```

---

## Sendable

Every type that crosses an actor boundary must be `Sendable`. In this project,
that means virtually all model types.

```swift
// ✓ Value types are implicitly Sendable if all stored properties are Sendable
struct EntityID: Hashable, Codable, Sendable { let raw: String }

// ✓ Enums with Sendable associated values are Sendable
enum GameEffect: Codable, Sendable, Equatable { ... }

// ✗ Closure properties break Sendable unless marked @Sendable
struct Interaction {
    var effect: (WorldSnapshot) -> TurnOutcome  // NOT Sendable
}
```

**Rule:** if the compiler gives you a `Sendable` warning, fix the type — don't suppress it with `@unchecked Sendable` unless you have a rock-solid reason.

---

## Actors

```swift
// ✓ Actor: single mutable state owner
actor GameWorld {
    private(set) var snapshot: WorldSnapshot

    // All mutations go through one entry point
    func execute(_ command: Command) async -> TurnResult {
        let outcome = rules.resolve(command, in: snapshot)  // pure call
        snapshot = outcome.snapshot                          // single mutation point
        for event in outcome.events { events.yield(event) }
        return outcome.result
    }
}

// ✓ Accessing actor state from outside — always await
let current = await world.snapshot

// ✗ Never bypass actor isolation
// (the compiler prevents this — do not reach for nonisolated as a workaround)
```

Reentrancy: actor methods can be preempted at `await` points. If your actor
accumulates state between two `await`s, that state can be stale by the time
execution resumes. Design actor methods to be as short as possible between suspension points.

---

## Structured Concurrency

```swift
// ✓ Use TaskGroup for coordinated concurrent work
await withTaskGroup(of: Void.self) { group in
    group.addTask { await renderLoop() }
    group.addTask { await inputLoop() }
    // Both tasks are cancelled and awaited when the group exits
}

// ✗ Never use Task.detached for work that's part of the game loop
// (detached tasks escape structured lifetime — leaks, dangling references)
Task.detached { await someWork() }

// ✓ For fire-and-forget background work that must be scoped, add to group
group.addTask { await Autosave.shared.scheduleSave(of: world) }
```

---

## AsyncStream

```swift
// ✓ Creating a stream with a continuation
let (stream, continuation) = AsyncStream.makeStream(of: GameEvent.self)

// ✓ Yielding values (from actor)
continuation.yield(.message("The door creaks open."))

// ✓ Consuming in a for-await loop
for await event in stream {
    await console.render(event)
}

// ✓ Finishing the stream
continuation.finish()
```

`AsyncStream` buffers values if the consumer is slower than the producer. For this game's
throughput that's fine. Do not use `AsyncThrowingStream` unless errors need to propagate
through the stream itself.

---

## Pure Functions

The turn resolver is a pure function. Pure means:
- No `print`, no `readLine`, no file I/O
- No mutation of external state
- No randomness unless seeded (and seed is an input)
- Same input → same output, always

```swift
// ✓ Pure: takes value, returns value
func resolveMove(_ dir: Direction, _ state: WorldSnapshot) -> TurnOutcome {
    guard let passage = state.currentRoom(state)?.components.exits?.byDirection[dir] else {
        return .blocked("There's no exit in that direction.")
    }
    var next = state
    next.playerLocation = passage.destination
    return TurnOutcome(snapshot: next, events: [.movedTo(passage.destination)], result: .ok)
}

// ✗ Impure: mutates shared state or calls I/O
func resolveMove(_ dir: Direction, state: inout WorldSnapshot) {
    print("You go \(dir).")          // side effect
    state.playerLocation = ...       // mutation of caller's state
}
```

---

## Codable

```swift
// ✓ Let the compiler synthesise Codable — only define CodingKeys if you need custom names
struct WorldSnapshot: Codable {
    var entities: [EntityID: Entity]
    var playerLocation: EntityID
    var schemaVersion: Int           // always include in saveable types
}

// ✓ Encode with explicit options (don't rely on encoder defaults)
let data = try JSONEncoder.pretty.encode(snapshot)

// ✓ Atomic write (crash-safe)
try data.write(to: saveURL, options: .atomic)

// ✗ Never encode closures — they're not Codable and will crash at runtime
```

---

## Error Handling

```swift
// ✓ Typed errors with meaningful cases
enum SaveError: Error {
    case unsupportedVersion(Int)
    case corrupted(underlying: Error)
    case fileNotFound
}

// ✓ Propagate with throws, handle at the boundary
func load() async throws -> WorldSnapshot {
    let data = try Data(contentsOf: saveURL)
    return try SaveMigrator.decode(data)
}

// ✓ At the shell boundary: show a user-friendly message, don't crash
do {
    let snapshot = try await saveStore.load()
} catch SaveError.fileNotFound {
    await console.render(.info("No save found. Starting a new game."))
} catch {
    await console.render(.error("Save corrupted. Starting fresh."))
}

// ✗ Never use try! in production code outside test fixtures
let data = try! Data(contentsOf: saveURL)  // crashes on missing file
```

---

## Property Wrappers

```swift
// ✓ Use property wrappers for reusable, cross-cutting concerns:
//   - validation (@Clamped)
//   - automatic effect emission (@Flag)
//   - NOT for business logic

@propertyWrapper
struct Clamped<T: Comparable> {
    private var value: T
    let range: ClosedRange<T>
    var wrappedValue: T {
        get { value }
        set { value = min(max(newValue, range.lowerBound), range.upperBound) }
    }
    init(wrappedValue: T, _ range: ClosedRange<T>) {
        self.range = range
        self.value = min(max(wrappedValue, range.lowerBound), range.upperBound)
    }
}

// ✗ Don't use property wrappers to hide complex side effects
```

---

## Macros

```swift
// ✓ Use macros to eliminate mechanical, repetitive boilerplate
// ✓ Use macros to move validation to compile time (dangling exit checks)
// ✗ Don't macro-ify things the compiler already synthesises (Codable, CaseIterable)
// ✗ Don't add macros before the engine is working end-to-end (Phase 5+)

// ✓ Freestanding: produce a value
let room = #Room("library", name: "Dusty Library", exits: [...])

// ✓ Attached: add members to a type
@ComponentStorage
struct ComponentSet { ... }
```

Macros require a separate compiler-plugin target (`EscapeMacros`). They slow cold
builds. Only add a macro when the equivalent hand-written code appears 3+ times.

---

## Swift Testing

```swift
import Testing

// ✓ Descriptive test names (read like sentences)
@Test func unlockingDoorConsumesKey() {
    let world = Fixtures.libraryWithLockedDoor
    let brassKey = EntityID(raw: "brassKey")
    let oakDoor = EntityID(raw: "oakDoor")

    let outcome = RuleSet.standard.resolve(.use(brassKey, on: oakDoor), in: world)

    #expect(outcome.snapshot.entities[oakDoor]?.components.lockable?.locked == false)
    #expect(outcome.snapshot.entities[brassKey] == nil)
    #expect(outcome.events.contains(.message("door.unlocks")))
}

// ✓ Use #require for preconditions (test fails cleanly if not met)
let entity = try #require(outcome.snapshot.entities[oakDoor])

// ✓ Tag related tests
@Suite("RuleSet — movement") struct MovementTests { ... }
@Suite("Parser — scope resolution") struct ScopeTests { ... }
```

---

## Common Pitfalls

| Pitfall | Fix |
|---|---|
| Closure in a `Codable` type | Replace with a `GameEffect` enum value |
| `inout` state across subsystems | Route through `GameWorld` actor |
| `print` in engine code | Use `Console.render(_:)` |
| `Task.detached` | Add to structured `TaskGroup` |
| `@unchecked Sendable` | Fix the actual `Sendable` violation |
| Missing `schemaVersion` in saveable type | Add `var schemaVersion: Int` |
| `import Combine` at top level | Wrap in `#if canImport(Combine)` |
| Third-party dependency | Use Foundation or stdlib alternative |
| Force-unwrap in production | Use `guard let` + typed error |
