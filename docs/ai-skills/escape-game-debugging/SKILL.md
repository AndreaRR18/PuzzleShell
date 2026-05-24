---
name: escape-game-debugging
description: >
  Use this skill when hitting a bug, test failure, concurrency error, macro
  expansion issue, or unexpected game behaviour. Triggers on: "this test fails",
  "concurrency warning", "actor isolation error", "Sendable error", "the macro
  doesn't expand", "the save file is corrupted", "the parser doesn't recognise",
  "the effect isn't applied", "the game loop hangs", or any debugging scenario.
  Guides systematic diagnosis before reaching for a fix.
---

# Debugging Guide — PuzzleShell

Diagnose before fixing. Wrong diagnosis → wrong fix → new bug.

---

## Concurrency Errors

### "Expression is 'async' but is not marked with 'await'"

```swift
// ✗ Missing await
let result = world.execute(command)

// ✓ Fix
let result = await world.execute(command)
```

### "Sending [type] risks causing data races"

This means a non-`Sendable` value is crossing an actor boundary.

**Diagnosis:**
1. Identify the type the compiler flagged
2. Check if it's a model type — it should be `Sendable`
3. If it's a closure: replace with a `GameEffect` value
4. If it's a class: consider making it an actor or struct

```swift
// ✗ Closure crossing actor boundary — not Sendable
let handler: (WorldSnapshot) -> Void = { ... }
await world.execute(handler)   // compiler error

// ✓ Fix: use Sendable data
await world.execute(.use(keyID, on: doorID))
```

### "Actor-isolated property can not be referenced from a non-isolated context"

```swift
// ✗ Accessing actor state without await
let snap = world.snapshot  // error if outside actor

// ✓ Fix
let snap = await world.snapshot
```

### "Actor-isolated instance method can not be referenced from a '@Sendable' closure"

```swift
// ✗ Actor method in a @Sendable closure
let task = Task { world.execute(command) }  // world.execute is actor-isolated

// ✓ Fix — explicitly await in the task
let task = Task { await world.execute(command) }
```

---

## Turn Resolver Bugs

**Symptom:** A command doesn't produce the expected snapshot or events.

**Diagnosis steps:**
1. Write a failing test first — this isolates the exact input/output
2. Call `RuleSet.standard.resolve(command, in: snapshot)` directly in a test
3. Inspect `outcome.snapshot` — which fields changed unexpectedly?
4. Inspect `outcome.events` — what was yielded?
5. Check the `Condition` tree — add a `debugPrint(condition)` temporarily

```swift
// Minimal reproduction — always start here
let world = Fixtures.libraryWithLockedDoor
let outcome = RuleSet.standard.resolve(.use("brassKey", on: "oakDoor"), in: world)
print(outcome.snapshot.entities["oakDoor"]?.components.lockable?.locked ?? "missing")
print(outcome.events)
```

**Common causes:**
- `Condition` evaluating the wrong entity ID (typo in `"brassKey"` vs `"brass_key"`)
- `then`/`else` branches swapped in a `.requires` effect
- Effect applied to the wrong entity (wrong ID in `unlock(entityID)`)
- Item not actually in player inventory (check `Fixtures` setup)

---

## Parser Bugs

**Symptom:** Input isn't recognised, or resolves to the wrong command.

**Diagnosis steps:**
1. Test just the tokeniser: `Tokenizer.tokenize("get the brass key")` → `[Token]`
2. Test just verb resolution: does the first token match a `Verb`?
3. Test just scope resolution: is the entity visible in the current `Scope`?

```swift
// Isolate each stage
let tokens = Tokenizer().tokenize("get the brass key")
// Expected: [.word("get"), .word("brass"), .word("key")]  (articles stripped)

let verb = VerbResolver(vocabulary: .standard).resolve(tokens)
// Expected: (.take, remainder: [.word("brass"), .word("key")])

let scope = Scope(room: world.currentRoom, inventory: world.playerInventory)
let result = ScopeResolver().resolve(nounPhrase: ["brass", "key"], in: scope)
// Expected: .found(EntityID("brassKey"))
```

**Common causes:**
- Synonym missing from `Vocabulary.verbAliases` (e.g., `"grab"` not mapped to `.take`)
- Noise word not in `Vocabulary.noiseWords` (e.g., `"the"` getting into noun phrase)
- Entity not in scope — check that it's in the room's contents or player inventory
- Two entities with similar descriptions → `needsClarification` (expected behaviour)

---

## Save / Load Bugs

**Symptom:** Save file is corrupted, load fails, or loaded state differs from saved state.

**Diagnosis steps:**
1. Run the round-trip test: `try SaveStore.load(SaveStore.save(snapshot))` == `snapshot`
2. Inspect the JSON manually: `cat Saves/save.json | python3 -m json.tool`
3. Check `schemaVersion` is present in the JSON
4. If `Codable` synthesis failed silently: add an explicit `encode(to:)` and check each field

**Common causes:**
- New field added to `WorldSnapshot` without bumping `schemaVersion`
- `Optional` field missing in old save (decoder returns `nil`, not error)
- `EntityID` key in `[EntityID: Entity]` dictionary — ensure `EntityID` has correct `Codable` that round-trips via its `raw` string
- Atomic write failed silently — check return value of `write(to:options:)`

**Checking for silent Codable failure:**
```swift
// Temporarily make the encoder strict
let encoder = JSONEncoder()
let data = try encoder.encode(snapshot)
let decoded = try JSONDecoder().decode(WorldSnapshot.self, from: data)
assert(decoded == snapshot, "Round-trip failed: \(decoded)")
```

---

## Macro Expansion Bugs (Phase 5)

**Symptom:** Macro expansion produces wrong code, or a diagnostic is emitted incorrectly.

**Diagnosis steps:**
1. Use `assertMacroExpansion` in a test — don't debug in the full build
2. Add a `print` in the macro implementation to inspect `node` syntax tree
3. Use Xcode's "Expand Macro" context menu on the usage site

```swift
// In the macro test, print the expanded source to verify
assertMacroExpansion(
    "#Room(\"lib\", name: \"Library\", description: \"Dark.\")",
    expandedSource: "...",  // check actual output vs expected
    macros: ["Room": RoomMacro.self]
)
```

**Common causes:**
- Wrong `SyntaxKind` when extracting arguments from `node`
- String literal argument not unwrapped from `StringLiteralExprSyntax`
- Diagnostic `column` off-by-one (use `node.position` not a hardcoded column)
- Plugin not registered in `@main CompilerPlugin` conformance

---

## Game Loop Hangs

**Symptom:** The CLI hangs and doesn't accept input.

**Diagnosis steps:**
1. Check that both `TaskGroup` children are `addTask`ed — if only the renderer
   is added, the loop waits forever for the input task
2. Check `ScriptedConsole` — if the script is exhausted it returns `nil` (EOF),
   which should exit the loop, not hang
3. Check for a deadlock: two actors awaiting each other

```swift
// Input loop exits cleanly when readLine returns nil
while let line = await console.readLine() {
    // ...
}
// If readLine returns nil, this task completes → group finishes → @main exits
```

**Actor deadlock pattern to avoid:**
```swift
// ✗ Deadlock: GameWorld awaiting SaveStore, SaveStore awaiting GameWorld
actor GameWorld {
    func execute(_ command: Command) async {
        await saveStore.save(snapshot)  // if saveStore calls back into world...
    }
}
```
Keep `SaveStore` independent: pass the snapshot value directly (not the actor).

---

## Checklist Before Opening a Bug Report

- [ ] Can I reproduce with a failing unit test on a pure function?
- [ ] Is this a `Codable` issue? Run the round-trip test
- [ ] Is this a `Sendable` / concurrency compiler error? Check actor boundaries
- [ ] Is this a scope issue in the parser? Check what's in the player's Scope
- [ ] Is this a `Condition` evaluation issue? Check the condition tree manually
- [ ] Have I checked the `Fixtures` setup for the test scenario?
- [ ] Is the `schemaVersion` correct in any save file involved?
