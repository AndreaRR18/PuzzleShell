---
name: swift-testing
description: >
  Use this skill before writing any test in this project. Covers the Swift
  Testing framework patterns, test layering strategy, fixture design, and
  ScriptedConsole usage for integration tests. Triggers on: "write a test",
  "add tests", "how do I test this", "test the resolver", "test the parser",
  "test save/load", "integration test", "playthrough test", "what should I
  test here", or any testing question during development.
---

# Testing Strategy — PuzzleShell

This project targets >80% coverage as a floor, not an aspiration.
The pure functional core makes this achievable without mocks.

All test targets use **Swift Testing** (`@Test`, `#expect`, `#require`).

---

## Test Layers

| Layer | Target | What to test | Mock needed? |
|---|---|---|---|
| Turn resolver | `EngineTests` | Pure function outcomes | No |
| Parser | `EngineTests` | String → `Command` mappings | No |
| Scope / ambiguity | `EngineTests` | Crafted `Scope` values | No |
| Effects | `EngineTests` | `[GameEffect]` applied to snapshot | No |
| Save / migrate | `RuntimeTests` | Round-trip + v1 fixture | No |
| Full playthrough | `RuntimeTests` | `ScriptedConsole` wins the game | No |

The engine never needs mocks because `RuleSet` is a pure function and all I/O
is behind the `Console` protocol with a `ScriptedConsole` test double.

---

## Test File Locations

```
Tests/
├─ Shared/
│  └─ Fixtures.swift          ← shared test data (WorldSnapshot snapshots)
├─ EngineTests/
│  ├─ RuleSetTests.swift       ← turn resolver tests
│  ├─ ParserTests.swift        ← parser pipeline tests
│  ├─ ScopeResolverTests.swift ← disambiguation tests
│  └─ EffectTests.swift        ← applying GameEffect lists
└─ RuntimeTests/
   ├─ SaveStoreTests.swift     ← round-trip + schema migration
   └─ PlaythroughTests.swift   ← ScriptedConsole end-to-end
```

---

## Writing Resolver Tests

```swift
import Testing
@testable import EscapeEngine

@Suite("RuleSet — item use") struct ItemUseTests {

    @Test func unlockingDoorConsumesKey() throws {
        // Arrange — use a fixture, not inline WorldSnapshot construction
        let world = Fixtures.libraryWithLockedDoor  // snapshot
        let brassKey = EntityID(raw: "brassKey")
        let oakDoor  = EntityID(raw: "oakDoor")

        // Act — pure function call, no async needed
        let outcome = RuleSet.standard.resolve(.use(brassKey, on: oakDoor), in: world)

        // Assert — check the new snapshot and the events
        let door = try #require(outcome.snapshot.entities[oakDoor])
        #expect(door.components.lockable?.locked == false)
        #expect(outcome.snapshot.entities[brassKey] == nil)      // consumed
        #expect(outcome.events.contains(.message("door.unlocks")))
        #expect(outcome.result == .ok)
    }

    @Test func usingKeyInWrongRoomShowsMessage() {
        let world = Fixtures.playerInCorridor              // player NOT in oak door room
        let outcome = RuleSet.standard.resolve(
            .use(EntityID(raw: "brassKey"), on: EntityID(raw: "oakDoor")),
            in: world
        )
        #expect(outcome.events.contains(.message("key.nothingHere")))
        #expect(outcome.snapshot == world)                 // world unchanged
    }
}
```

**Pattern:** Arrange with `Fixtures.*`, Act with a single `resolve` call, Assert on
`outcome.snapshot` and `outcome.events`. Always verify that failures leave the snapshot unchanged.

---

## Writing Parser Tests

```swift
@Suite("Parser — basic commands") struct ParserBasicTests {

    let parser = Parser(vocabulary: .standard)

    @Test(arguments: [
        ("take lamp",    Command.take(EntityID(raw: "lamp"))),
        ("get lamp",     Command.take(EntityID(raw: "lamp"))),
        ("t lamp",       Command.take(EntityID(raw: "lamp"))),
        ("grab the lamp", Command.take(EntityID(raw: "lamp"))),
    ])
    func takeSynonymsResolveCorrectly(input: String, expected: Command) throws {
        let scope = Fixtures.scopeWithLamp
        let result = parser.parse(input, scope: scope)
        guard case .command(let cmd) = result else {
            Issue.record("Expected .command, got \(result)")
            return
        }
        #expect(cmd == expected)
    }
}

@Suite("Parser — ambiguity") struct AmbiguityTests {

    @Test func ambiguousNounRequestsClarification() {
        let scope = Fixtures.scopeWithTwoKeys   // brass key + rusty key
        let result = Parser(vocabulary: .standard).parse("use key", scope: scope)
        guard case .needsClarification(_, let options) = result else {
            Issue.record("Expected .needsClarification")
            return
        }
        #expect(options.count == 2)
    }
}
```

---

## Writing Effect Tests

```swift
@Suite("GameEffect — application") struct EffectApplicationTests {

    @Test func grantAddsEntityToInventory() throws {
        var world = Fixtures.emptyInventory
        let lamp = EntityID(raw: "lamp")
        world = RuleSet.standard.apply([.grant(lamp)], to: world).snapshot

        let player = try #require(world.entities[world.playerInventory])
        #expect(player.components.container?.contents.contains(lamp) == true)
    }

    @Test func consumeRemovesEntityFromWorld() {
        var world = Fixtures.playerHoldingBrassKey
        let brassKey = EntityID(raw: "brassKey")
        let outcome = RuleSet.standard.apply([.consume(brassKey)], to: world)
        #expect(outcome.snapshot.entities[brassKey] == nil)
    }

    @Test func requiresEvaluatesConditionBranches() {
        let world = Fixtures.libraryWithLockedDoor
        let effect = GameEffect.requires(
            condition: .inRoom(EntityID(raw: "library")),
            then: [.message("in.library")],
            else: [.message("not.in.library")]
        )
        let outcome = RuleSet.standard.apply([effect], to: world)
        #expect(outcome.events.contains(.message("in.library")))
    }
}
```

---

## Writing Save / Migration Tests

```swift
@Suite("SaveStore — persistence") struct SaveStoreTests {

    @Test func roundTripPreservesSnapshot() async throws {
        let original = Fixtures.midGameSnapshot
        let store = SaveStore(url: URL.temporaryDirectory.appending(path: "test-save.json"))

        try await store.save(original)
        let loaded = try await store.load()

        #expect(loaded == original)
    }

    @Test func v1FixtureUpgradesToCurrentVersion() throws {
        let v1Data = try Data(contentsOf: Bundle.module.url(
            forResource: "save_v1_fixture", withExtension: "json")!)
        let snapshot = try SaveMigrator.decode(v1Data)
        #expect(snapshot.schemaVersion == SaveMigrator.current)
    }
}
```

Add a JSON fixture file `Tests/Fixtures/save_v1_fixture.json` representing a real
v1 save. This is the regression test that catches migration bugs.

---

## Writing Playthrough Tests

```swift
@Suite("Playthrough — winning the game") struct PlaythroughTests {

    @Test func winningPlaythroughCompletesSuccessfully() async throws {
        let world = GameWorld(initial: WorldBuilder.build(), rules: .standard)
        let console = ScriptedConsole(script: [
            "look",
            "take brass key",
            "go north",
            "use brass key on oak door",
            "go north",
            // ... complete winning sequence
        ])

        let result = await runGame(world: world, console: console)
        #expect(result == .won)
        #expect(console.unconsumedInputs.isEmpty)  // all input was used
    }
}
```

`ScriptedConsole` is an `actor` in `EscapeRuntime` that:
- Serves canned input lines from a queue
- Captures all rendered events
- Returns `.none` (simulating EOF) when the queue is exhausted

---

## Fixtures Design

```swift
// Tests/Shared/Fixtures.swift
enum Fixtures {
    // Minimal snapshots — only entities relevant to the test
    static var emptyRoom: WorldSnapshot { ... }
    static var libraryWithLockedDoor: WorldSnapshot { ... }
    static var playerHoldingBrassKey: WorldSnapshot { ... }
    static var scopeWithLamp: Scope { ... }
    static var scopeWithTwoKeys: Scope { ... }
    static var midGameSnapshot: WorldSnapshot { ... }
}
```

**Rules for fixtures:**
- Keep them minimal — only the entities needed for the test scenario
- Never use the full `WorldBuilder.build()` snapshot in unit tests; use targeted fixtures
- Use `WorldBuilder.build()` only in playthrough / integration tests
- Static `let` or computed `var` — use `var` when the test will mutate the snapshot

---

## Coverage Targets

| Module | Minimum coverage |
|---|---|
| `EscapeEngine/Model` | 90% |
| `EscapeEngine/Rules` | 90% |
| `EscapeEngine/Parser` | 85% |
| `EscapeRuntime` | 75% |
| `EscapeContent` | 60% (data, harder to cover meaningfully) |

Run coverage with: `swift test --enable-code-coverage`

---

## Common Mistakes

| Mistake | Fix |
|---|---|
| Using full `WorldBuilder.build()` in unit tests | Use a targeted `Fixture` |
| `async` test for a pure resolver | Remove `async` — `resolve` is synchronous |
| Not verifying the snapshot is unchanged on failure | Always `#expect(outcome.snapshot == initialWorld)` |
| No test for the `.else` branch of `.requires` | Always test both branches |
| Forgetting to save a v1 fixture file for migration tests | Add it as a test resource |
| `try!` in test setup | Use `try #require(...)` — test fails cleanly |
