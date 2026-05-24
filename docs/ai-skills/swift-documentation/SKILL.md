---
name: swift-documentation
description: >
  Use this skill when deciding what to document, how to write documentation
  comments, or when setting up DocC for this project. Triggers on: "add
  documentation", "write a doc comment", "document this function", "set up
  DocC", "what needs a comment", "should I add a comment here", "write the
  README section for X", or any documentation question. Contains the
  documentation philosophy and standards for PuzzleShell.
---

# Documentation Standards — PuzzleShell

---

## Core Philosophy

Well-named identifiers are documentation. A comment that restates the name is
noise. Only document the **why** — hidden constraints, surprising invariants,
workarounds, or behaviour that would confuse a careful reader.

**Default: write no comment.** Add one only when you can answer "what would a
future reader get wrong without this?"

---

## Comment Standards

### When to write a doc comment

```swift
// ✓ Worth documenting — explains a non-obvious constraint
/// Always returns a new snapshot; never mutates in place.
/// Safe to call on any thread because WorldSnapshot is a value type.
func resolve(_ command: Command, in state: WorldSnapshot) -> TurnOutcome

// ✓ Worth documenting — explains why something is absent
/// No async here intentionally. RuleSet is a pure function;
/// async would hide I/O calls that must not exist in this layer.
struct RuleSet: Sendable { ... }

// ✗ Skip — the name already says it
/// Resolves a move command.
func resolveMove(_ direction: Direction, _ state: WorldSnapshot) -> TurnOutcome

// ✗ Skip — Codable conformance needs no explanation
/// Encodes the game state to JSON.
struct WorldSnapshot: Codable { ... }
```

### Comment length rule

One sentence max for code comments. If you need more, it belongs in a
`DECISIONS.md` entry or in the PR description.

### Never do this

```swift
// MARK: - Properties        ← adds noise, IDEs handle navigation
// MARK: Begin component setup

/// This function is called by GameWorld.execute(_:)   ← caller docs rot fast

/// Added for issue #42 to fix the key serialization bug  ← belongs in git, not code
```

---

## DocC Comments — When to Use

DocC comments (`///`) are appropriate for:
- `public` API in `EscapeEngine` that other developers will call
- Protocol requirements where the contract is non-obvious
- Any type where the Xcode Quick Help should be meaningful

They are **not** required for:
- Internal/private helpers
- Types with self-explanatory names and trivial behaviour
- Test code

### DocC format

```swift
/// The only entry point that mutates the world.
///
/// All mutation is serialised by actor isolation, so callers never need
/// to coordinate — concurrent `execute` calls are queued automatically.
///
/// - Parameter command: The parsed player command to resolve.
/// - Returns: The turn result, indicating success, blockage, win, or quit.
func execute(_ command: Command) async -> TurnResult
```

Use `- Parameter`, `- Returns`, `- Throws` only when the parameter/return/error
semantics are not obvious from the types alone.

---

## What Must Be Documented

| Item | Documentation required |
|---|---|
| Architecture invariants | In CLAUDE.md §3 (not in code) |
| Phase decisions | In CLAUDE.md §11 status + PR description |
| Schema version bumps | In `SaveMigrator` enum with the migration reason |
| Non-obvious `Condition` trees | Inline comment on the `Interaction` |
| Cross-platform path logic | Brief comment in `SaveStore` explaining the `#if` |
| `#if canImport(Combine)` blocks | Brief comment: "macOS-only; excluded from Linux build" |

---

## DECISIONS.md

For significant architecture decisions that aren't obvious from the code:
create or append to `docs/DECISIONS.md`. Format:

```markdown
## YYYY-MM-DD: [Decision title]

**Context:** What problem were we solving?
**Decision:** What did we choose?
**Consequences:** What tradeoffs does this create?
**Alternatives rejected:** What else was considered and why rejected?
```

Examples of decisions worth recording:
- Why `AsyncStream` instead of `Combine` for the event channel
- Why `GameEffect` is data instead of closures
- Why `EntityID` is a struct wrapping `String` instead of a plain `String` typealias
- Why `@Flag` projectedValue returns `GameEffect` instead of just setting a flag directly

Do **not** record obvious or reversible decisions.

---

## README.md

The README should contain:
1. **What it is** — one sentence
2. **How to build** — `swift build`
3. **How to run** — `swift run escape-game-cli`
4. **How to test** — `swift test`
5. **How to play** — command vocabulary (Appendix A of the spec)
6. **Architecture overview** — link to CLAUDE.md for the full picture

Keep it under 100 lines. Developers wanting depth will read CLAUDE.md.

---

## Inline `TODO`s

Use `TODO` only for tracked work that will be resolved within the current phase.
Never commit a `TODO` that spans phase boundaries — turn it into a GitHub issue.

```swift
// TODO: Phase 3 — replace with 3-stage parser
let verb = line.split(separator: " ").first
```

Never commit `fatalError("TODO")` or `fatalError("not implemented")` in
production code (only in test stubs or macro plugin development).
