---
name: escape-game-architecture
description: >
  Use this skill when implementing, extending, or reasoning about any part of
  the PuzzleShell engine architecture. Triggers on: "add a new command",
  "add a new component", "add a room/item", "extend the parser", "add a new
  effect", "how does the turn loop work", "where does this logic go", "how are
  effects applied", "how does the actor work", "how does the event stream flow",
  or any design question about the engine. Contains the complete architecture
  reference for the Entity-Component model, GameEffect data model, actor
  ownership, turn resolution pipeline, and event flow.
---

# Engine Architecture — PuzzleShell

This is the authoritative reference for how the engine works. Read before adding
any new behaviour, type, or command.

---

## 1. The Three Layers

```
┌─────────────────────────────────────────────────────────┐
│  EscapeEngine (pure)                                     │
│  Entity / Component / GameEffect / Condition             │
│  WorldSnapshot  →  RuleSet  →  TurnOutcome               │
│  Parser (tokenize → verb → scope)                        │
│  No I/O. No actors. No randomness.                       │
└──────────────────────┬──────────────────────────────────┘
                       │ used by
┌──────────────────────▼──────────────────────────────────┐
│  EscapeRuntime (imperative shell)                        │
│  GameWorld actor  —  owns WorldSnapshot                  │
│  SaveStore actor  —  JSON persistence                    │
│  Console protocol + TerminalConsole                      │
│  @main structured concurrency loop                       │
└──────────────────────┬──────────────────────────────────┘
                       │ uses
┌──────────────────────▼──────────────────────────────────┐
│  EscapeContent                                           │
│  World data: rooms, items, interactions                  │
│  Authored via #Room/#Item (Phase 5) or WorldBuilder      │
└─────────────────────────────────────────────────────────┘
```

---

## 2. Entity-Component Model

Everything in the world (rooms, items, the player) is an `Entity`:

```
Entity
├─ id: EntityID         (stable, Hashable, Codable)
└─ components: ComponentSet
   ├─ describable: Describable?   (name + description text)
   ├─ portable: Portable?         (can be picked up)
   ├─ container: Container?       (has contents, can be open/locked)
   ├─ openable: Openable?         (can be opened without a key)
   ├─ lockable: Lockable?         (can be locked/unlocked with a key)
   └─ exits: Exits?               (room exits in each Direction)
```

**Adding capability to an entity = adding a component. Never add methods to Entity.**

### Composition examples

| Entity | Components |
|---|---|
| Room | `Describable` + `Exits` |
| Locked room exit (door) | `Describable` + `Lockable` |
| Takeable lamp | `Describable` + `Portable` |
| Locked chest | `Describable` + `Container` + `Lockable` |
| Open box | `Describable` + `Container` + `Openable` |
| Player | `Container` (their inventory) |

---

## 3. WorldSnapshot — Single Source of Truth

```swift
struct WorldSnapshot: Codable, Sendable, Equatable {
    var entities: [EntityID: Entity]      // the entire world
    var playerLocation: EntityID          // current room
    var playerInventory: EntityID         // player entity ID (a Container)
    var flags: [String: Bool]             // puzzle/choice state
    var visited: Set<EntityID>            // rooms visited
    var turn: Int                         // turn counter
    var schemaVersion: Int               // save compatibility
}
```

There is no other game state. If you need to track something, it belongs here —
either as a flag, a component property, or a new field (requires schema version bump).

---

## 4. GameEffect — How Behaviour Works

Effects are pure data. The engine interprets them in sequence:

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

### Writing an interaction

```swift
Interaction(
    verb: .use, target: EntityID(raw: "brassKey"),
    effects: [
        .requires(
            condition: .inRoom(EntityID(raw: "oakDoor")),
            then: [
                .unlock(EntityID(raw: "oakDoor")),
                .message("door.unlocks"),
                .consume(EntityID(raw: "brassKey"))
            ],
            else: [.message("key.nothingHere")]
        )
    ]
)
```

---

## 5. Turn Resolution Pipeline

```
User input (String)
    │
    ▼
Parser.parse(line, scope: snapshot)
    │
    ├─ .command(Command)  ──────────────────────────────────┐
    ├─ .needsClarification(prompt, options) → render + loop │
    └─ .failure(ParseFailure) → render error                │
                                                            ▼
                                        GameWorld.execute(command) [actor]
                                            │
                                            ▼
                                    RuleSet.resolve(command, in: snapshot) [pure]
                                            │
                                            ▼
                                    TurnOutcome
                                    ├─ snapshot: WorldSnapshot (new)
                                    ├─ events: [GameEvent]
                                    └─ result: TurnResult (.ok / .blocked / .won / .quit)
                                            │
                                    GameWorld commits snapshot
                                    GameWorld yields events to AsyncStream
                                            │
                                    Renderer: for await event in eventStream
                                            │
                                    Console.render(event)
```

**The resolver never touches the actor or the stream. The actor never calls the parser.**

---

## 6. Adding a New Command

1. Add the case to `Command` enum in `EscapeEngine/Model/Command.swift`
2. Add a resolver function in `EscapeEngine/Rules/RuleSet+CommandName.swift`
3. Add the dispatch case to `RuleSet.resolve(_:in:)`
4. Add `Verb` alias(es) to `Vocabulary`
5. Write tests covering: success, failure, edge cases
6. No changes needed in `GameWorld` or `@main`

---

## 7. Adding a New Component

1. Define `struct NewCapability: Component { ... }` in `EscapeEngine/Model/Components/`
2. Add `var newCapability: NewCapability?` to `ComponentSet`
3. Update `WorldBuilder` (or macros in Phase 5) to set the component where needed
4. Add resolver logic in relevant `RuleSet` functions
5. Write tests for the new component's interactions

---

## 8. Adding a New GameEffect Case

1. Add the case to `GameEffect` enum
2. Add interpreter logic in `RuleSet` (the function that applies effects)
3. Add tests: given snapshot + `[.newEffect(...)]` → expected snapshot
4. If the effect changes `WorldSnapshot` structure: bump `schemaVersion`

---

## 9. Event Flow

`GameEffect` = internal state change (processed by `RuleSet`)
`GameEvent` = UI notification (yielded to `AsyncStream`, rendered by `Console`)

They are different types. Effects change the world; events describe what happened.

---

## 10. Concurrency Map

| Component | Isolation | Why |
|---|---|---|
| `WorldSnapshot` | value type | Copied across boundaries |
| `RuleSet` | `Sendable` struct | Pure, no state |
| `GameWorld` | actor | Owns mutable snapshot |
| `SaveStore` | actor | File I/O serialised |
| `Console` protocol | `Sendable` | Used by both tasks |
| `ScriptedConsole` | actor | Stateful input queue (tests) |
| `AsyncStream` | `Sendable` continuation | Cross-task event channel |

---

## 11. World Authoring (Phases 1–4: WorldBuilder)

Before macros exist, rooms and items are built imperatively:

```swift
enum WorldBuilder {
    static func build() -> WorldSnapshot {
        var entities: [EntityID: Entity] = [:]

        let library = Entity(
            id: EntityID(raw: "library"),
            components: ComponentSet(
                describable: Describable(
                    name: "Dusty Library",
                    text: "Shelves sag under forgotten books. A heavy oak door stands north."
                ),
                exits: Exits(byDirection: [
                    .north: Passage(to: EntityID(raw: "corridor"),
                                    lock: Lock(keyID: EntityID(raw: "brassKey")))
                ])
            )
        )
        entities[library.id] = library

        return WorldSnapshot(
            entities: entities,
            playerLocation: EntityID(raw: "library"),
            playerInventory: EntityID(raw: "player"),
            flags: [:],
            visited: [],
            turn: 0,
            schemaVersion: SaveMigrator.current
        )
    }
}
```
