# Styles and Themes

## Why reusable styles?

Repeated formatting definitions make application output inconsistent and harder to maintain. `Style` stores a formatting definition once so it can be reused throughout an application.

## Create a style

```python
from termtint import Style

success = Style("green", style="bold")
print(success("Tests passed"))
success.print("Release published")
```

## Chain styles

Style methods return new style objects.

```python
base = Style("cyan")
title = base.bold().underline()
note = base.italic()

print(title("Build report"))
print(note("Updated just now"))
```

## Compose styles

```python
from termtint import Style

color = Style("yellow")
emphasis = Style(style="bold")
warning = color + emphasis

print(warning("Disk space is low"))
```

## Use semantic themes

Semantic roles describe why a message is being shown, not which color it happens to use.

Built-in documented roles:

| Role | Typical purpose |
|---|---|
| `success` | Completed operation |
| `error` | Failure or error |
| `warning` | Caution |
| `info` | Informational message |
| `muted` | Secondary or less prominent text |

```python
from termtint import styled

print(styled("Backup complete", theme="success"))
print(styled("Connection lost", theme="error"))
print(styled("Retry recommended", theme="warning"))
```

## Define a custom theme

```python
from termtint import Theme, Style

application_theme = Theme({
    "success": Style("green", style="bold"),
    "error": Style("white", bg="red", style="bold"),
    "brand": {"rgb": (120, 80, 255), "style": "bold"},
})

application_theme.print("Service ready", "success")
application_theme.print("API unavailable", "error")
```

## Extend a theme

```python
extended = application_theme.extend(
    notice={"color256": 214, "style": "italic"}
)
```

## Global theme selection

The documented API includes `set_theme()` and `reset_theme()`:

```python
from termtint import set_theme, reset_theme, styled

set_theme(application_theme)
print(styled("Application started", theme="brand"))
reset_theme()
```

Use global theme state deliberately in libraries and concurrent applications. Prefer explicit theme objects when isolation between components is important.
