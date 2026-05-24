---
name: phase-tracker
description: >
  Use this skill when starting work on a new phase, deciding what to implement
  next, checking what's done, or planning the next task. Triggers on: "what
  should I work on next", "start phase X", "what's the next step", "is X done",
  "what does phase 2 involve", "what are the deliverables", "am I done with
  phase 1", or any question about development sequencing. Always check CLAUDE.md
  §11 for the current phase status before using this skill — this skill has the
  detail; CLAUDE.md has the live status.
---

# Phase Tracker — PuzzleShell

Always read CLAUDE.md §11 first for live status (⬜/🔄/✅).
This skill has the detailed deliverables and definition of done for each phase.

---

## Phase 1 — Core Model

**Goal:** Implement all pure model types and the turn resolver for the three
most fundamental commands. Unit tests from day one.

**Deliverables:**

```
EscapeEngine/Model/
  EntityID.swift          — struct EntityID: Hashable, Codable, Sendable
  Entity.swift            — struct Entity: Codable, Sendable, Identifiable
  Component.swift         — protocol Component: Codable, Sendable, Equatable
  ComponentSet.swift      — struct ComponentSet: Codable, Sendable, Equatable
  Components/
    Describable.swift
    Portable.swift
    Container.swift
    Openable.swift
    Lockable.swift
    Exits.swift
  GameEffect.swift        — enum GameEffect: Codable, Sendable, Equatable
  Condition.swift         — indirect enum Condition: Codable, Sendable, Equatable
  WorldSnapshot.swift     — struct WorldSnapshot: Codable, Sendable, Equatable
  Command.swift           — enum Command: Sendable, Equatable
  Direction.swift         — enum Direction: Hashable, Codable, Sendable
  Passage.swift
  TurnOutcome.swift
  TurnResult.swift
EscapeEngine/Rules/
  RuleSet.swift           — struct RuleSet: Sendable
  RuleSet+Move.swift
  RuleSet+Take.swift
  RuleSet+Look.swift
  RuleSet+Effects.swift   — func apply([GameEffect], to: WorldSnapshot) -> TurnOutcome
Tests/Shared/Fixtures.swift
Tests/EngineTests/
  RuleSetTests.swift
  EffectTests.swift
```

**Definition of done:**
- [ ] All model types compile with Swift 6.3 strict concurrency
- [ ] `move`, `take`, `look` commands resolve correctly
- [ ] `GameEffect` interpreter applies all implemented cases correctly
- [ ] Tests pass: >90% coverage on model + rules
- [ ] No `print` or `readLine` anywhere in `EscapeEngine`
- [ ] No `inout` state threading
- [ ] `WorldSnapshot` round-trips through `JSONEncoder`/`JSONDecoder` without data loss

---

## Phase 2 — Runtime & Concurrency

**Goal:** Wrap the pure engine in an actor, build the async event loop, inject Console.

**Deliverables:**

```
EscapeRuntime/
  GameWorld.swift         — actor GameWorld
  Console.swift           — protocol Console: Sendable
  TerminalConsole.swift   — struct TerminalConsole: Console
  Autosave.swift          — actor Autosave
  GameEvent.swift         — enum GameEvent: Sendable (distinct from GameEffect)
Sources/escape-game-cli/
  Main.swift              — @main with withTaskGroup
Tests/RuntimeTests/
  PlaythroughTests.swift  — ScriptedConsole basic playthrough (no winning yet)
Tests/Shared/
  ScriptedConsole.swift   — actor ScriptedConsole: Console
```

**Definition of done:**
- [ ] `GameWorld` actor compiles with zero concurrency warnings in strict mode
- [ ] `@main` runs: accepts input, resolves commands, renders output
- [ ] Renderer and input loop are separate `TaskGroup` child tasks
- [ ] Autosave schedules debounced background save without stalling input
- [ ] `ScriptedConsole` feeds input and captures all rendered events
- [ ] Basic playthrough test passes (move between rooms, take items)
- [ ] No `Task.detached` anywhere

---

## Phase 3 — Parser

**Goal:** Replace naive string split with the 3-stage pipeline.

**Deliverables:**

```
EscapeEngine/Parser/
  Token.swift
  Tokenizer.swift         — lowercase, strip articles, map synonyms
  Vocabulary.swift        — struct Vocabulary: Sendable (verbs, aliases, directions)
  Verb.swift              — enum Verb: String, CaseIterable, Sendable
  NounPhrase.swift
  Scope.swift             — what entities are visible to the player
  ScopeResolver.swift     — match noun phrases to EntityIDs
  Parser.swift            — ParseResult enum + parse(_:scope:) -> ParseResult
Tests/EngineTests/
  ParserTests.swift
  ScopeResolverTests.swift
```

**Definition of done:**
- [ ] All command aliases in Appendix A of the spec work (`g`, `t`, `i`, etc.)
- [ ] Articles stripped: `"take the lamp"` == `"take lamp"`
- [ ] Ambiguous noun → `.needsClarification` (test with two keys in scope)
- [ ] Unknown noun → `.failure(.cantSee)` with specific message
- [ ] `use X on Y` correctly binds direct + indirect objects
- [ ] Parser tests: >85% coverage on `EscapeEngine/Parser`
- [ ] Game loop uses the new parser (remove old naive parsing)

---

## Phase 4 — Persistence

**Goal:** Full save/load with schema versioning and atomic writes.

**Deliverables:**

```
EscapeRuntime/
  SaveStore.swift         — actor SaveStore
  SaveMigrator.swift      — enum SaveMigrator (current version = 1 initially)
  SaveError.swift
Tests/RuntimeTests/
  SaveStoreTests.swift    — round-trip test
Tests/Fixtures/
  save_v1_fixture.json    — snapshot of current schema for migration regression
```

**Definition of done:**
- [ ] `save` → `load` round-trip preserves `WorldSnapshot` exactly (`Equatable`)
- [ ] Atomic write (`options: .atomic`) verified — no partial writes
- [ ] `schemaVersion` is present in every saved file
- [ ] `SaveMigrator` handles the current version (trivially) + throws on unknown version
- [ ] Cross-platform paths work: macOS `~/Documents/EscapeGameSaves/` + Linux `./Saves/`
- [ ] `save` and `load` commands integrated into game loop
- [ ] Add `save_v1_fixture.json` to test resources now (before schema ever changes)
- [ ] Migration test: loading the v1 fixture succeeds and produces current schema version

---

## Phase 5 — Macros & Property Wrappers

**Goal:** Add `EscapeMacros` compiler plugin; port content authoring to macro DSL.

**Deliverables:**

```
Sources/EscapeMacros/
  RoomMacro.swift
  ItemMacro.swift
  ComponentStorageMacro.swift
  Plugin.swift            — @main CompilerPlugin
EscapeEngine/
  PropertyWrappers/
    Flag.swift
    Clamped.swift
Tests/EscapeMacrosTests/
  RoomMacroTests.swift    — assertMacroExpansion tests
  ComponentStorageMacroTests.swift
Package.swift             — updated with macro target + swift-syntax dep
```

**Definition of done:**
- [ ] `@ComponentStorage` generates typed accessors — hand-written versions removed
- [ ] `#Room` macro expands correctly (test with `assertMacroExpansion`)
- [ ] `#Room` validates exit destinations at compile time
- [ ] `#Item` macro expands correctly
- [ ] `@Flag` projectedValue returns `.setFlag(key, value)`
- [ ] `@Clamped` clamps on set
- [ ] All content in `EscapeContent` ported to macro DSL
- [ ] Cold build time documented; acceptable for development iteration
- [ ] `WorldBuilder` plain-Swift version kept as a commented fallback

---

## Phase 6 — Content & Polish

**Goal:** Complete 5–6 room world, win condition as data, full command set, polished copy.

**Deliverables:**
- All 6 rooms with descriptions, exits, and items from the content guide
- Win condition declared as `WinCondition` data (not in a handler)
- `help` command renders command vocabulary
- `inventory` command renders player inventory
- `open`/`drop` commands implemented in `RuleSet`
- All narrative strings in `en.strings` (no inline literals)
- Error copy: `"You can't see a X here."`, `"It's already open."`, etc.
- Full playthrough test passes: start → collect both keys → unlock both doors → win

**Definition of done:**
- [ ] `swift run escape-game-cli` → playable game, winnable
- [ ] Full playthrough test (`ScriptedConsole`) reaches `.won`
- [ ] All 6 rooms reachable
- [ ] Both key-lock puzzles work
- [ ] `help` lists all available commands
- [ ] `save` / `load` work mid-game
- [ ] No `TODO` or `fatalError("not implemented")` in production code
- [ ] README updated with how to play

---

## Sequencing Rules

1. **Never start Phase N+1 until Phase N's definition of done is fully checked.**
2. **Phase 5 (macros) is optional** — if time is tight, ship with `WorldBuilder` and add macros later.
3. **Phase 6 content** can be developed incrementally alongside Phases 3–4 (one room at a time), as long as tests cover each addition.
4. **Tests always first** — write the test, then the implementation, for every resolver/parser/effect.
