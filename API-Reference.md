# API Reference

This page summarizes the public API documented by TermTint. For exact signatures and defaults, consult the installed version's source and docstrings.

## Functional styling

### `colored()`

Applies a foreground color and optional styling/background configuration to text.

```python
from termtint import colored

print(colored("Success", "green"))
print(colored("Notice", "white", bg="blue"))
print(colored("Custom", rgb=(138, 43, 226)))
print(colored("Indexed", color256=196))
```

### `styled()`

Unified styling entry point supporting named colors, RGB, 256-color values, backgrounds, multiple text styles, themes, and optional fallback.

```python
from termtint import styled

print(styled("Header", color="cyan", style="bold"))
print(styled("Alert", color="black", bg="yellow", style=["bold", "underline"]))
print(styled("Accent", rgb=(255, 128, 0), fallback=True))
print(styled("Complete", theme="success"))
```

## Reusable objects

### `Style`

An immutable styling definition that can be called with text, applied with `.apply()`, printed with `.print()`, chained, and composed.

```python
from termtint import Style

heading = Style("cyan", style="bold").underline()
print(heading("System status"))
heading.print("Ready")
```

Common documented methods:

| Method | Purpose |
|---|---|
| `.bold()` | Add bold styling |
| `.italic()` | Add italic styling |
| `.underline()` | Add underline |
| `.reverse()` | Reverse foreground/background |
| `.strikethrough()` | Add strikethrough |
| `.dim()` | Add dim styling |
| `.with_color(color)` | Set named foreground color |
| `.with_rgb(rgb)` | Set RGB foreground |
| `.with_color256(code)` | Set 256-color foreground |
| `.with_bg(bg)` | Set named background |
| `.with_bg_rgb(rgb)` | Set RGB background |
| `.with_bg_color256(code)` | Set 256-color background |
| `.with_style(style)` | Set or override text styles |
| `.with_theme(role)` | Set semantic role |
| `.with_fallback(fallback)` | Configure color fallback |

`Style` instances are immutable: chaining returns a new style rather than changing the original.

The `+` operator composes style definitions:

```python
base = Style("yellow")
emphasis = Style(style="bold")
warning = base + emphasis
print(warning("Careful"))
```

### `Theme`

A role-to-style mapping for consistent semantic formatting.

```python
from termtint import Theme, Style

theme = Theme({
    "success": Style("green", style="bold"),
    "danger": {"color": "red", "style": ["bold", "underline"]},
    "brand": {"rgb": (120, 80, 255), "style": "bold"},
})

theme.print("Ready", "success")
```

Documented theme operations include `.extend()` and `.print()`. Global theme helpers include `set_theme()` and `reset_theme()`.

## Capability detection

- `supports_color(stream=None)`
- `supports_256color(stream=None)`
- `supports_truecolor(stream=None)`

These functions inspect the destination terminal/stream and relevant environment configuration. Pass a stream when checking a destination other than the default output stream.

## Color state controls

- `enable_color()`
- `disable_color()`
- `reset_color_state()`

These provide programmatic control over color behavior. Reset restores automatic detection.

## ANSI utilities

- `strip_ansi(text)`: removes supported ANSI formatting and OSC hyperlink sequences.
- `visible_len(text)`: estimates visible terminal column width after ignoring ANSI sequences.

## Convenience print helpers

Documented helpers include:

- `print_black()`
- `print_red()`
- `print_green()`
- `print_yellow()`
- `print_blue()`
- `print_magenta()`
- `print_cyan()`
- `print_white()`
- `print_rgb()`
- `print_256()`

They support standard `print()` keyword arguments such as `sep`, `end`, `file`, and `flush`.

## Imports

The examples use imports from the top-level `termtint` package. If an import differs in a particular installed version, check that version's `src/termtint/__init__.py` and release notes.
