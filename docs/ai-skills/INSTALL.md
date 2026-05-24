# AI Skills — Installation Guide

This directory contains Claude Code skills for the PuzzleShell project.
Three skills were auto-installed during project setup:

```
.claude/skills/update-claude-md/     ✅ installed
.claude/skills/swift-consistency/    ✅ installed
.claude/skills/swift-best-practices/ ✅ installed
```

The remaining skills are here and need to be moved to `.claude/skills/`:

```
docs/ai-skills/escape-game-architecture/
docs/ai-skills/swift-testing/
docs/ai-skills/escape-game-content/
docs/ai-skills/escape-game-macros/
docs/ai-skills/phase-tracker/
docs/ai-skills/swift-documentation/
docs/ai-skills/escape-game-debugging/
```

## Install all remaining skills

Run this from the project root:

```bash
cp -r docs/ai-skills/escape-game-architecture .claude/skills/
cp -r docs/ai-skills/swift-testing            .claude/skills/
cp -r docs/ai-skills/escape-game-content      .claude/skills/
cp -r docs/ai-skills/escape-game-macros       .claude/skills/
cp -r docs/ai-skills/phase-tracker            .claude/skills/
cp -r docs/ai-skills/swift-documentation      .claude/skills/
cp -r docs/ai-skills/escape-game-debugging    .claude/skills/
```

Or as a one-liner:

```bash
for skill in escape-game-architecture swift-testing escape-game-content escape-game-macros phase-tracker swift-documentation escape-game-debugging; do
  cp -r "docs/ai-skills/$skill" .claude/skills/
done
```

## Skill Descriptions

| Skill | When AI uses it |
|---|---|
| `update-claude-md` | Updating CLAUDE.md after phase completions or decisions |
| `swift-consistency` | Before writing any new file or type |
| `swift-best-practices` | For general Swift 6.3 patterns and pitfalls |
| `escape-game-architecture` | When adding commands, components, or effects |
| `swift-testing` | Before writing any test |
| `escape-game-content` | When adding rooms, items, or interactions |
| `escape-game-macros` | During Phase 5 macro development |
| `phase-tracker` | When checking what to work on next |
| `swift-documentation` | When deciding what to document |
| `escape-game-debugging` | When hitting bugs or concurrency errors |
