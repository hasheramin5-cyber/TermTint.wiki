# Roadmap and Research Areas

This page separates documented stabilization priorities from possible future investigations. Ideas below are not promises or confirmed implementation commitments.

## Stabilization priorities documented by the project

- Public API stability and backward compatibility.
- Reliable environment-variable and stream behavior.
- Cross-platform validation, including Windows Virtual Terminal support.
- Unicode display-width behavior.
- Preserving a standard-library-only runtime.

## Potential engineering investigations

These are research directions, not existing features:

### Terminal profile simulator

A deterministic test harness that emulates combinations of TTY state, environment variables, terminal identifiers, and color tiers. This could make compatibility tests reproducible without requiring many physical terminals.

### Explainable capability diagnostics

A diagnostic API that reports not only the detected color tier but the reasons behind the decision, such as redirected stream, `TERM=dumb`, or a color override. This should be designed carefully to avoid exposing unstable internal details as permanent public API.

### ANSI input safety analysis

A narrowly scoped utility for identifying potentially dangerous terminal control sequences in untrusted text. This would require a clearly defined threat model and must not be advertised as a complete terminal security sanitizer without rigorous coverage.

### Unicode width conformance suite

A test corpus for combining marks, East Asian width, variation selectors, regional indicators, and joined emoji sequences, comparing expected width behavior against documented terminal-width conventions.

### Degradation observability

A way to inspect how a requested style was degraded, helping developers understand why a True Color request became a basic ANSI color or plain text.

## Scope guard

TermTint should remain a focused text-styling library. New work should be evaluated against its size, dependency policy, maintenance cost, portability, and public API stability. A feature that turns it into a full TUI framework is outside its current stated scope.
