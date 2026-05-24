---
name: escape-game-content
description: >
  Use this skill when adding or modifying game content — rooms, items,
  puzzles, interactions, or the win condition. Triggers on: "add a room",
  "add an item", "create a puzzle", "add an interaction", "author game
  content", "what rooms should we have", "the world design", "add a new
  key and door", "create the win condition", "WorldBuilder", or any content
  authoring question. Contains the complete world design for PuzzleShell
  and the patterns for adding content correctly.
---

# Game Content Guide — PuzzleShell

This skill covers the intended world design and the patterns for authoring
content. All content lives in `EscapeContent/` and is built by `WorldBuilder`
(Phases 1–4) or macros (Phase 5+).

---

## The World — 5 Rooms

```
[Cellar] ─ up ─► [Library] ─ north ─► [Corridor] ─ east ─► [Study]
                                            │
                                          north
                                            │
                                        [Gallery]
                                            │
                                          north
                                            │
                                       [Exit Room]  ← WIN
```

| Room ID | Name | Description hint | Key exit |
|---|---|---|---|
| `cellar` | Damp Cellar | Dusty, musty, starting room | Up to library |
| `library` | Dusty Library | Bookshelves, oak door north | North (locked: brassKey) |
| `corridor` | Stone Corridor | Torch-lit passage | East, north |
| `study` | The Study | Desk with items | Dead-end, contains ironKey |
| `gallery` | Portrait Gallery | Eerie paintings | North (locked: ironKey) |
| `exitRoom` | Moonlit Garden | The escape! | Win condition room |

---

## Item Catalogue

| Item ID | Name | Location | Component(s) | Purpose |
|---|---|---|---|---|
| `brassKey` | Brass Key | `cellar` | `Portable` | Unlocks `oakDoor` (library→corridor) |
| `ironKey` | Iron Key | `study` (on desk) | `Portable` | Unlocks `galleryDoor` (corridor→gallery) |
| `lamp` | Oil Lamp | `library` | `Portable` | Narrative; reveals hidden inscription |
| `oldBook` | Old Leather Book | `library` (on shelf) | `Portable` | Reveals clue for gallery puzzle |
| `oakDoor` | Heavy Oak Door | Passage, `library`→`corridor` | `Lockable` | Requires `brassKey` |
| `galleryDoor` | Iron-banded Door | Passage, `corridor`→`gallery` | `Lockable` | Requires `ironKey` |
| `desk` | Carved Oak Desk | `study` | `Container` (open) | Contains `ironKey` |
| `hiddenCompartment` | Hidden Compartment | `cellar` | `Container`, `Lockable` | Optional — extra lore |

---

## Win Condition

The win condition is a **declarative data rule**, not a hard-coded handler:

```swift
// In WorldBuilder or #Room macro
WinCondition(
    trigger: .enteredRoom(EntityID(raw: "exitRoom")),
    message: "win.escaped"
)
```

When the player enters `exitRoom`, `RuleSet` checks the win condition and
returns `TurnResult.won`. The game loop then renders the victory message and exits.

---

## Authoring Content — Phase 1–4 (WorldBuilder)

### Adding a Room

```swift
// In EscapeContent/WorldBuilder.swift
let study = Entity(
    id: EntityID(raw: "study"),
    components: ComponentSet(
        describable: Describable(
            name: "The Study",
            text: "A battered desk dominates the room. Shelves of dusty ledgers line the walls."
        ),
        exits: Exits(byDirection: [
            .west: Passage(to: EntityID(raw: "corridor"))  // no lock
        ])
    )
)
entities[study.id] = study
```

### Adding a Takeable Item

```swift
let ironKey = Entity(
    id: EntityID(raw: "ironKey"),
    components: ComponentSet(
        describable: Describable(
            name: "Iron Key",
            text: "A heavy iron key, cold to the touch."
        ),
        portable: Portable()
    )
)
entities[ironKey.id] = ironKey

// Place it inside the desk container
entities[EntityID(raw: "desk")]!.components.container!.contents.insert(EntityID(raw: "ironKey"))
```

### Adding a Locked Door

A locked door in this engine is **an entity on a passage**, not a separate room:

```swift
// The passage from corridor to gallery is locked
exits: Exits(byDirection: [
    .north: Passage(
        to: EntityID(raw: "gallery"),
        lock: Lock(
            keyID: EntityID(raw: "ironKey"),
            onUnlock: [.message("galleryDoor.creaks")]
        )
    )
])
```

### Adding an Interaction

Interactions are authored as `[Interaction]` on a `WorldSnapshot` or on an
entity that has an `Interactable` component (add this component if needed):

```swift
Interaction(
    verb: .use,
    target: EntityID(raw: "lamp"),
    effects: [
        .requires(
            condition: .inRoom(EntityID(raw: "library")),
            then: [.reveal(EntityID(raw: "hiddenInscription")),
                   .message("lamp.revealInscription")],
            else: [.message("lamp.shine")]
        )
    ]
)
```

---

## Authoring Content — Phase 5+ (Macros)

```swift
// #Room macro — exits and locks validated at compile time
let library = #Room(
    "library",
    name: "Dusty Library",
    description: "Shelves sag under forgotten books. A heavy oak door stands north.",
    exits: [
        .north: .locked("oakDoor",
                         needs: "brassKey",
                         onUnlock: [.message("door.creaks")])
    ]
)

// #Item macro
let brassKey = #Item(
    "brassKey",
    name: "Brass Key",
    description: "A small brass key, slightly tarnished.",
    portable: true,
    startingIn: "cellar"
)
```

---

## Narrative String Keys

All player-facing strings use **localised keys**, never inline string literals:

```swift
// ✓ Key reference
.message("door.unlocks")

// ✗ Inline string
.message("The door unlocks with a satisfying click.")
```

Keys live in `EscapeContent/Strings/en.strings` (or equivalent). This makes
future localisation painless and keeps content data clean.

String key conventions:
- `<entity>.<action>` — e.g., `door.unlocks`, `key.nothingHere`, `lamp.shine`
- `room.<roomID>.description` — e.g., `room.library.description`
- `win.escaped` — the victory message

---

## Content Checklist for a New Room

- [ ] Room entity with `Describable` + `Exits` in `WorldBuilder`
- [ ] All exit passages reference valid room IDs
- [ ] If exit is locked: lock references a valid `EntityID` for the key
- [ ] Room added to the entity dictionary in `WorldSnapshot`
- [ ] Room's starting items are placed in its container contents (or as entities in the room — define containment convention)
- [ ] Description string added to `en.strings`
- [ ] At least one test: entering the room renders the correct description

## Content Checklist for a New Item

- [ ] Item entity with `Describable` + appropriate components
- [ ] Starting location set (which container it's in)
- [ ] If `Portable`: player can `take` it (test this)
- [ ] If key: a corresponding lock references its ID
- [ ] If interactable: `Interaction` defined in the content catalogue
- [ ] Description string in `en.strings`
- [ ] Test: intended interaction produces expected effects

---

## Avoiding Common Content Mistakes

| Mistake | Fix |
|---|---|
| Inline player-facing string literal in `GameEffect.message` | Use a key from `en.strings` |
| Placing item logic in a closure | Use `[GameEffect]` data |
| Room exit pointing to non-existent room ID | Verify all IDs in `WorldBuilder.validate()` |
| Forgetting to place an item in a container | Check containment in `WorldBuilder` |
| Win condition hard-coded in a command handler | Use `WinCondition` data type |
| Locked passage without a matching item | Always define the key item before the lock |
