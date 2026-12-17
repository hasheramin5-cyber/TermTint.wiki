# Colors and Styles

## Foreground colors

TermTint documents eight standard named colors:

`black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`.

```python
from termtint import colored

print(colored("Green text", "green"))
```

## RGB True Color

RGB uses a tuple of three integer channels, each in the range 0–255.

```python
from termtint import styled

print(styled("Custom violet", rgb=(138, 43, 226)))
```

## 256-color ANSI

Use an integer index from 0 through 255.

```python
from termtint import styled

print(styled("Indexed color", color256=196))
```

## Background colors

Background arguments mirror foreground color modes:

| Mode | Argument | Example |
|---|---|---|
| Named | `bg` | `bg="blue"` |
| RGB | `bg_rgb` | `bg_rgb=(255, 128, 0)` |
| 256-color | `bg_color256` | `bg_color256=236` |

```python
print(styled("White on blue", color="white", bg="blue"))
print(styled("Orange panel", bg_rgb=(255, 128, 0)))
print(styled("Dark panel", bg_color256=236))
```

Foreground options (`color`, `rgb`, `color256`) are mutually exclusive. Background options (`bg`, `bg_rgb`, `bg_color256`) are also mutually exclusive. One foreground mode can be combined with one background mode.

## Text styles

| Style | Meaning |
|---|---|
| `normal` | Normal text |
| `bold` | Bold intensity |
| `bright` | Bright/bold intensity |
| `dim` | Reduced intensity |
| `italic` | Italic |
| `underline` | Underline |
| `reverse` | Reverse video |
| `strikethrough` | Strikethrough |

`bold` and `bright` map to the same ANSI code in the documented implementation. Actual visual rendering depends on terminal and font support.

```python
print(styled("Important", style=["bold", "underline"]))
print(styled("Deprecated", style="strikethrough"))
```

## Combining options

```python
print(styled(
    "Deployment failed",
    color="white",
    bg="red",
    style=["bold", "underline"],
))
```

## Validation

Invalid named colors raise `ValueError`. RGB values and 256-color indices must remain within their documented ranges. Prefer explicit, valid values rather than relying on terminal-specific behavior.
