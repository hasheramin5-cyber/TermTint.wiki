# Terminal Compatibility

TermTint attempts to adapt output to the destination terminal rather than blindly emitting color codes.

## Capability tiers

| Capability | Meaning |
|---|---|
| Basic color | Standard ANSI 8/16-color support |
| 256-color | Indexed ANSI color support |
| True Color | 24-bit RGB color support |

Check capabilities:

```python
from termtint import supports_color, supports_256color, supports_truecolor

print(supports_color())
print(supports_256color())
print(supports_truecolor())
```

The detection functions can also inspect a supplied stream.

## Automatic detection inputs

The repository documentation describes checks involving:

- Whether the destination stream is a TTY (`isatty()`).
- `NO_COLOR`.
- `FORCE_COLOR`.
- `COLORTERM` values such as `truecolor` and `24bit`.
- Known terminal identifiers such as `xterm-256color`, `alacritty`, `kitty`, and `wezterm`.
- `TERM=dumb`.
- Windows Virtual Terminal processing.

Exact precedence is implementation-specific and should be verified against the release being used. The documented behavior states that `NO_COLOR` disables color in automatic mode and redirected output avoids ANSI formatting.

## Redirected output

When output is redirected to a file or pipe, TermTint avoids adding ANSI escape sequences in its automatic behavior.

```bash
python app.py > output.txt
```

This helps keep redirected logs readable by tools that do not interpret terminal control sequences.

## Environment variables

| Variable | Documented purpose |
|---|---|
| `NO_COLOR` | Disable color in automatic mode when present |
| `FORCE_COLOR` | Request color output; documented levels include 1, 2, and 3 |
| `COLORTERM` | Advertise terminal color capability |
| `TERM` | Identify terminal type; `dumb` disables color |

For exact precedence, consult the current implementation and tests. Do not assume all environment variables override explicit programmatic state in the same way.

## Programmatic controls

```python
from termtint import enable_color, disable_color, reset_color_state, styled

enable_color()
print(styled("Forced color", color="green"))

disable_color()
print(styled("Plain output", color="green"))

reset_color_state()
```

## Windows

On Windows 10 and 11, TermTint documents enabling Virtual Terminal processing through standard-library `ctypes` and the Win32 Console API. If VT mode cannot be enabled, it falls back to plain text rather than intentionally requiring an external runtime dependency.

## Smart fallback

When `fallback=True`, TermTint can degrade requested colors to a lower supported tier:

1. True Color to the nearest 256-color entry.
2. 256-color or RGB to the nearest basic ANSI color when only basic color is available.
3. Plain text when color is unavailable or disabled.

The documented RGB-to-256 conversion uses Euclidean RGB distance. Fallback is opt-in through the relevant styling call or `Style` configuration.
