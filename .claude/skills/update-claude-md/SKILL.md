---
name: update-claude-md
description: >
  Use this skill whenever CLAUDE.md needs updating — after a phase is completed,
  a new pattern is established, an architecture decision is revised, a new convention
  is agreed upon, or the phase status table needs updating. Trigger on: "update
  CLAUDE.md", "mark phase X done", "record this decision", "add this convention",
  "the architecture changed", or whenever a significant implementation choice
  diverges from what CLAUDE.md currently documents.
---

# Updating CLAUDE.md

CLAUDE.md is the single authoritative AI reference for this project. It must stay
accurate or it becomes harmful (AI acts on stale guidance). This skill defines what
to update, what to leave alone, and how to make changes cleanly.

---

## When to Update

| Trigger | Section to update |
|---|---|
| Phase completed | §11 Development Phases — change ⬜ to ✅ |
| Phase started | §11 — change ⬜ to 🔄 |
| New component type added | §5 Component Catalogue |
| New key type added | §4 Key Types |
| New `GameEffect` case added | §7 GameEffect Reference |
| New macro added | §8 Macros |
| Architecture decision changed | §3 Architecture Invariants or relevant section |
| New convention established | §12 Conventions |
| New "do not do" rule discovered | §13 What NOT to do |
| Module structure changed | §2 Module Structure |
| Schema version bumped | §9 Save System |
| New test layer added | §10 Testing Strategy |

## Phase Status Symbols

| Symbol | Meaning |
|---|---|
| ⬜ | Not started |
| 🔄 | In progress |
| ✅ | Complete |
| ⚠️ | Blocked / needs decision |

---

## What to Preserve

- **§3 Architecture Invariants** — only update if the team has explicitly agreed to change a core design principle. These are not guidelines; they are invariants. Do not soften the language.
- **§13 What NOT to do** — add to it freely; remove entries only if the underlying reason has been definitively resolved (e.g., macros are now complete, closures are no longer a risk).
- **The "Golden rule"** under §2 — do not change it.
- Module boundary rules — only update if the module structure itself changes.

---

## How to Make Changes

1. **Read the current CLAUDE.md first.** Never edit from memory.
2. Make surgical edits — change only the specific section relevant to the trigger.
3. Keep the same tone (declarative, not advisory). "Must" not "should."
4. If a section is getting long (>20 lines), consider splitting into a subsection rather than a new top-level section.
5. Update the table in §11 when completing a phase — do not delete completed phases.
6. After editing, re-read the changed section to verify accuracy.

---

## Phase Completion Checklist

When marking a phase complete (⬜ → ✅), also verify:

- [ ] All types introduced in that phase are listed in §4 Key Types
- [ ] All new components are in §5 Component Catalogue
- [ ] Any new patterns are reflected in §12 Conventions
- [ ] Any "don't do this" lessons from the phase are in §13
- [ ] If the phase introduced macros: §8 is accurate
- [ ] If the phase introduced save/migration: §9 is accurate

---

## Adding a New Architecture Invariant

Only add a §3 invariant if:
- It has been violated at least once and caused a real problem, OR
- It is so fundamental that violating it would break the core design

Format: one-sentence rule, then a code example showing CORRECT vs NEVER.

---

## Quick Reference: Section Numbers

```
§1  Project at a Glance
§2  Module Structure
§3  Architecture Invariants
§4  Key Types
§5  Component Catalogue
§6  Parser Pipeline
§7  GameEffect Reference
§8  Macros
§9  Save System
§10 Testing Strategy
§11 Development Phases
§12 Conventions
§13 What NOT to do
§14 Swift Feature Map
```
