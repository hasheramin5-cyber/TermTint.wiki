# Getting Started

## Requirements

- Python 3.9 or newer.
- A terminal that supports ANSI styling for colored output. When color is unavailable or disabled, TermTint can return plain text.
- No third-party runtime dependencies.

## Install from PyPI

```bash
python -m pip install termtint
```

Check that the package can be imported:

```bash
python -c "import termtint; print('TermTint is installed')"
```

## Your first styled message

```python
from termtint import colored, styled

print(colored("Operation completed", "green"))
print(styled("Warning", color="yellow", style="bold"))
print(styled("Critical error", color="white", bg="red", style=["bold", "underline"]))
```

## Choose an API

Use `colored()` for straightforward color output:

```python
from termtint import colored

message = colored("Connected", "green")
print(message)
```

Use `styled()` when you need multiple styles, RGB, backgrounds, or semantic themes:

```python
from termtint import styled

print(styled("Build failed", color="red", style=["bold", "underline"]))
print(styled("Service ready", theme="success"))
```

Use `Style` when the same formatting should be reused:

```python
from termtint import Style

success = Style("green", style="bold")
print(success("Tests passed"))
success.print("Deployment complete")
```

Use `Theme` when formatting should express meaning rather than fixed colors:

```python
from termtint import Theme, Style

theme = Theme({
    "success": Style("green", style="bold"),
    "error": Style("red", style="bold"),
})

print(theme("success", "All checks passed"))
```

## Check terminal capabilities

```python
from termtint import supports_color, supports_256color, supports_truecolor

if supports_truecolor():
    print("True Color is available")
elif supports_256color():
    print("256-color output is available")
elif supports_color():
    print("Basic ANSI color is available")
else:
    print("Use plain text output")
```

## Development installation

```bash
git clone https://github.com/hasheramin5-cyber/TermTint.git
cd TermTint
python -m venv .venv
```

Activate the environment:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the project with development dependencies:

```bash
python -m pip install -e ".[dev]"
```

## Next steps

- [Colors and Styles](Colors-and-Styles)
- [Styles and Themes](Styles-and-Themes)
- [API Reference](API-Reference)
