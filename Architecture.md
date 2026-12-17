# Architecture

## Architectural goals

TermTint is designed around a narrow set of goals:

1. Keep runtime dependencies at zero.
2. Expose a small, readable public API.
3. Separate style definitions from their application to text.
4. Detect terminal capabilities and avoid inappropriate escape output.
5. Degrade colors gracefully when requested.
6. Keep the package focused on text styling rather than terminal UI management.

## High-level flow

```text
Application code
      |
      v
Public API
  colored() / styled()
  Style / Theme / print helpers
      |
      v
Style resolution
  foreground + background
  text attributes + semantic role
      |
      v
Output capability decision
  explicit state / environment
  stream TTY / terminal capability
      |
      v
Color selection
  True Color / 256-color / basic ANSI / plain text
      |
      v
Formatted string or print output
```

## Main conceptual components

| Component | Responsibility |
|---|---|
| Functional API | Apply formatting directly to text |
| `Style` | Store immutable, reusable formatting definitions |
| `Theme` | Map semantic roles to style definitions |
| Capability detection | Determine supported color output |
| Fallback logic | Convert requested colors to a supported tier |
| ANSI utilities | Strip escape sequences and estimate visible width |
| Print helpers | Provide direct convenience output functions |

## Package layout

The repository uses a `src/` package layout:

```text
TermTint/
├── .github/
├── benchmarks/
├── docs/
├── src/
│   └── termtint/
├── tests/
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── SECURITY.md
└── pyproject.toml
```

This is a conceptual map of the repository's visible top-level structure. Consult the current branch for exact module names and implementation details.

## Data and dependency model

TermTint's runtime implementation is documented as standard-library-only. Development tools such as test runners, coverage tools, linters, and build tools are separate from runtime dependencies.

## Important boundaries

TermTint does not aim to own the terminal screen, manage cursor positions, implement interactive widgets, or provide a complete layout system. Those responsibilities belong to terminal UI frameworks.
