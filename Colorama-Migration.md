# Migrating from Colorama

TermTint is a focused option for projects that primarily need colored and styled terminal text through a small functional API.

## Basic color output

A typical Colorama usage:

```python
from colorama import Fore, Style

print(Fore.GREEN + "Success" + Style.RESET_ALL)
```

Equivalent TermTint usage:

```python
from termtint import colored

print(colored("Success", "green"))
```

## Multiple styles

TermTint provides a single call for combined formatting:

```python
from termtint import styled

print(styled("Important", color="yellow", style=["bold", "underline"]))
```

## Reusable style definitions

```python
from termtint import Style

success = Style("green", style="bold")
print(success("Completed"))
```

## Semantic roles

```python
from termtint import styled

print(styled("Saved", theme="success"))
print(styled("Could not connect", theme="error"))
```

## Capability detection

TermTint exposes:

```python
from termtint import supports_color, supports_256color, supports_truecolor
```

## Migration considerations

- Replace string concatenation of ANSI constants with `colored()` or `styled()`.
- Replace repeated formatting combinations with reusable `Style` objects.
- Use semantic themes when message meaning matters more than a fixed color.
- Review code that depends on Colorama stream wrappers or initialization side effects. TermTint has a different design and does not aim to be a drop-in replacement for every Colorama feature.
- Test redirected output, Windows terminals, and CI environments used by your application.

## Scope comparison

TermTint focuses on functional text styling, reusable styles, themes, color capability detection, and ANSI utilities. Colorama focuses on making ANSI color sequences work across platforms, including stream wrapping behavior. Choose based on the API and compatibility behavior your application requires.
