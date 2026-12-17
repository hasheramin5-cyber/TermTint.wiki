# TermTint Wiki

**A lightweight, zero-dependency Python library for colored and styled terminal output.**

TermTint provides a small, readable API for terminal colors, text styles, reusable style definitions, semantic themes, terminal capability detection, graceful color fallback, and ANSI text utilities.

- Repository: https://github.com/hasheramin5-cyber/TermTint
- Package: `termtint`
- Install: `pip install termtint`
- License: MIT
- Python: 3.9+
- Current documented release: `0.5.0`
- Project maturity: Beta

## Start here

| I want to... | Read |
|---|---|
| Install TermTint and print my first colored message | [Getting Started](Getting-Started) |
| Understand the available API | [API Reference](API-Reference) |
| Learn colors, backgrounds, and text styles | [Colors-and-Styles](Colors-and-Styles) |
| Reuse styles and compose themes | [Styles-and-Themes](Styles-and-Themes) |
| Understand terminal detection and fallback | [Terminal-Compatibility](Terminal-Compatibility) |
| Remove ANSI codes or measure visible text width | [ANSI-Utilities](ANSI-Utilities) |
| Understand internal components | [Architecture](Architecture) |
| Move from Colorama | [Colorama-Migration](Colorama-Migration) |
| Run tests and contribute | [Development-and-Testing](Development-and-Testing) |
| Build and publish a release | [Release-and-Publishing](Release-and-Publishing) |
| Review limitations and common questions | [FAQ-and-Limitations](FAQ-and-Limitations) |

## What TermTint provides

- Named ANSI foreground and background colors.
- 24-bit RGB True Color and 256-color ANSI.
- Eight text styles: normal, bold, bright, dim, italic, underline, reverse, and strikethrough.
- Functional helpers: `colored()` and `styled()`.
- Immutable, reusable `Style` objects.
- Role-based `Theme` definitions.
- Terminal and stream capability checks.
- Automatic color degradation when `fallback=True`.
- Respect for color-control environment variables and redirected output.
- Windows 10/11 Virtual Terminal support.
- `strip_ansi()` and `visible_len()` utilities.
- Convenience print helpers.

## Design scope

TermTint focuses on styling terminal text. It is not a terminal UI framework and does not provide progress bars, interactive widgets, cursor control, screen management, tables, Markdown rendering, or syntax highlighting.

## Documentation status

This Wiki documents the public behavior described by the repository's README and existing documentation. The codebase remains the source of truth. Where implementation details or platform behavior are not explicitly guaranteed, this Wiki avoids making stronger claims.
