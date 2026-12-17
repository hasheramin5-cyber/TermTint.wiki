# ANSI Utilities

TermTint includes helpers for working with strings that contain terminal escape sequences.

## `strip_ansi(text)`

Removes supported ANSI SGR formatting and OSC hyperlink escape codes.

```python
from termtint import styled, strip_ansi

formatted = styled("  READY  ", color="green", bg="black", style="bold")
plain = strip_ansi(formatted)

print(plain)
```

Useful cases include:

- Writing clean text to log files.
- Comparing formatted output in tests.
- Preparing text for systems that should not receive terminal control sequences.

Do not treat this helper as a general-purpose sanitizer for every possible terminal control protocol unless the implementation explicitly guarantees that behavior.

## `visible_len(text)`

Estimates visible terminal column width while ignoring ANSI escape sequences.

```python
from termtint import styled, visible_len

label = styled("Hello", color="cyan", style="bold")
width = visible_len(label)
padding = max(0, 20 - width)

print(label + " " * padding + "| next column")
```

Python's built-in `len()` counts string code points, including escape-sequence characters. `visible_len()` is intended to estimate displayed terminal columns instead.

## Unicode behavior and limitations

The documented implementation uses Unicode metadata to account for:

- Wide East Asian characters as width 2.
- Combining and control characters as width 0.

Complex grapheme clusters, including some emoji joined with zero-width joiners and regional-indicator flags, can render differently across terminals and fonts. The documented function measures per Unicode code point and should therefore be treated as an estimate, not a universal terminal-layout engine.
