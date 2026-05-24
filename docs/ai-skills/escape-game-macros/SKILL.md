---
name: escape-game-macros
description: >
  Use this skill when working on Phase 5 (macros and property wrappers), or
  when any macro or property wrapper question arises. Triggers on: "implement
  the #Room macro", "implement the #Item macro", "@ComponentStorage macro",
  "@Flag wrapper", "@Clamped wrapper", "macro plugin setup", "EscapeMacros
  target", "SwiftSyntax", "compiler plugin", or any macro development question.
  Do NOT use macros before Phase 4 is complete.
---

# Macros & Property Wrappers — PuzzleShell (Phase 5)

**Prerequisite: Phases 1–4 must be complete (engine is playable end-to-end)
before starting any macro work.**

Macros are ergonomics, not correctness. Every macro has a plain-Swift fallback.
Ship first, add macros second.

---

## Package Setup

```swift
// Package.swift additions for Phase 5
.target(
    name: "EscapeMacros",
    dependencies: [
        .product(name: "SwiftSyntaxMacros", package: "swift-syntax"),
        .product(name: "SwiftCompilerPlugin", package: "swift-syntax"),
    ]
),
.macro(
    name: "EscapeMacros",
    dependencies: [...]
),
// Update EscapeContent to depend on EscapeMacros
.target(name: "EscapeContent", dependencies: ["EscapeEngine", "EscapeMacros"]),
```

Add `swift-syntax` to dependencies:
```swift
.package(url: "https://github.com/swiftlang/swift-syntax.git",
         from: "600.0.1")
```

Note: `swift-syntax` is the one permitted indirect dependency (it's the stdlib
for macro development and has no runtime component in the shipping binary).

---

## 1. Freestanding Macro: `#Room`

### Declaration (in `EscapeEngine` or a shared macro declarations target)

```swift
@freestanding(expression)
public macro Room(
    _ id: String,
    name: String,
    description: String,
    exits: [Direction: ExitSpec] = [:]
) -> Entity = #externalMacro(module: "EscapeMacros", type: "RoomMacro")
```

### What it expands to

```swift
// Input:
let library = #Room(
    "library",
    name: "Dusty Library",
    description: "Shelves sag under forgotten books.",
    exits: [.north: .locked("oakDoor", needs: "brassKey")]
)

// Expands to:
let library = Entity(
    id: EntityID(raw: "library"),
    components: ComponentSet(
        describable: Describable(name: "Dusty Library",
                                  text: "Shelves sag under forgotten books."),
        exits: Exits(byDirection: [
            .north: Passage(to: EntityID(raw: "oakDoor"),
                            lock: Lock(keyID: EntityID(raw: "brassKey")))
        ])
    )
)
```

### Compile-time validation the macro performs
- All exit destination IDs must resolve to entities declared in the same `WorldBuilder` scope (or be forward-declared via a macro registry — advanced)
- All lock `needs:` key IDs must be valid entity IDs

### Implementation skeleton (EscapeMacros/RoomMacro.swift)

```swift
import SwiftSyntax
import SwiftSyntaxMacros

public struct RoomMacro: ExpressionMacro {
    public static func expansion(
        of node: some FreestandingMacroExpansionSyntax,
        in context: some MacroExpansionContext
    ) throws -> ExprSyntax {
        // 1. Extract arguments from `node`
        // 2. Validate exit destination IDs against known room IDs
        // 3. Emit Entity(...) initialiser expression
        // 4. On validation failure: context.diagnose(...) — compile error
    }
}
```

---

## 2. Freestanding Macro: `#Item`

```swift
@freestanding(expression)
public macro Item(
    _ id: String,
    name: String,
    description: String,
    portable: Bool = false,
    startingIn container: String? = nil
) -> Entity = #externalMacro(module: "EscapeMacros", type: "ItemMacro")
```

Expansion adds `Portable` component if `portable: true`. The `startingIn`
parameter generates a registration call that inserts the item into the named
container's `contents`.

---

## 3. Attached Macro: `@ComponentStorage`

Generates typed accessors and `has<T>(_:)` on `ComponentSet`:

```swift
@attached(member, names: arbitrary)
@attached(extension, conformances: Codable, Sendable, Equatable)
public macro ComponentStorage() = #externalMacro(module: "EscapeMacros",
                                                  type: "ComponentStorageMacro")
```

### Usage

```swift
@ComponentStorage
struct ComponentSet {
    @ComponentSlot var describable: Describable?
    @ComponentSlot var portable:    Portable?
    @ComponentSlot var container:   Container?
    @ComponentSlot var openable:    Openable?
    @ComponentSlot var lockable:    Lockable?
    @ComponentSlot var exits:       Exits?
}
```

### What the macro generates

```swift
// For each @ComponentSlot property, generates:
subscript<T: Component>(_ type: T.Type) -> T? {
    get { ... }
    set { ... }
}

func has<T: Component>(_ type: T.Type) -> Bool {
    return self[T.self] != nil
}

func merging(_ other: ComponentSet) -> ComponentSet { ... }
```

This means you never edit `ComponentSet` by hand when adding a new component —
just add a `@ComponentSlot var newCapability: NewCapability?`.

---

## 4. Property Wrapper: `@Flag`

```swift
@propertyWrapper
public struct Flag {
    private var value: Bool
    public let key: String

    public var wrappedValue: Bool {
        get { value }
        set { value = newValue }
    }

    public var projectedValue: GameEffect {
        .setFlag(key, value)
    }

    public init(wrappedValue: Bool, _ key: String) {
        self.value = wrappedValue
        self.key = key
    }
}
```

### Usage in a puzzle definition

```swift
struct VaultPuzzle {
    @Flag("vault.opened") var opened = false

    mutating func open() -> [GameEffect] {
        opened = true
        return [$opened]   // projectedValue: .setFlag("vault.opened", true)
    }
}
```

---

## 5. Property Wrapper: `@Clamped`

```swift
@propertyWrapper
public struct Clamped<T: Comparable> {
    private var value: T
    public let range: ClosedRange<T>

    public var wrappedValue: T {
        get { value }
        set { value = min(max(newValue, range.lowerBound), range.upperBound) }
    }

    public init(wrappedValue: T, _ range: ClosedRange<T>) {
        self.range = range
        self.value = min(max(wrappedValue, range.lowerBound), range.upperBound)
    }
}

// Usage:
@Clamped(0...100) var lightLevel: Int = 100
```

---

## Testing Macros

Macro tests use `assertMacroExpansion` from `SwiftSyntaxMacrosTesting`:

```swift
import SwiftSyntaxMacrosTesting
import Testing

@Suite("RoomMacro") struct RoomMacroTests {

    @Test func basicRoomExpansion() {
        assertMacroExpansion(
            """
            let room = #Room("library", name: "Dusty Library",
                             description: "Shelves sag.")
            """,
            expandedSource: """
            let room = Entity(id: EntityID(raw: "library"),
                components: ComponentSet(describable: Describable(
                    name: "Dusty Library", text: "Shelves sag.")))
            """,
            macros: ["Room": RoomMacro.self]
        )
    }

    @Test func invalidExitDestinationProducesDiagnostic() {
        // Test that referencing a non-existent room ID emits a compile error
        assertMacroExpansion(
            """
            let room = #Room("x", name: "X", exits: [.north: .to("nonexistent")])
            """,
            expandedSource: "...",
            diagnostics: [
                DiagnosticSpec(message: "Room 'nonexistent' is not defined",
                               line: 1, column: 1)
            ],
            macros: ["Room": RoomMacro.self]
        )
    }
}
```

---

## When NOT to Use Macros

| Situation | Use instead |
|---|---|
| Synthesising `Codable` | Let the compiler do it |
| Synthesising `CaseIterable` | Let the compiler do it |
| One-off entity creation | Inline `Entity(...)` initialiser |
| Complex business logic | `RuleSet` pure functions |
| Before Phase 4 is complete | `WorldBuilder` hand-written code |

---

## Macro Development Build Times

Macros add a compiler plugin target that runs as a separate process. Cold build
times increase noticeably. To keep iteration fast:

- Develop macros in their own test suite (`assertMacroExpansion`) — no need to
  build the full game to test expansion logic
- Use `swift package test --filter EscapeMacros` to run only macro tests
- The plain-Swift `WorldBuilder` fallback is always available; don't let macro
  compile times block game development
