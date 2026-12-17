# Development and Testing

## Requirements

Use Python 3.9 or newer. The project documents development dependencies through the `dev` extra.

## Clone and configure

```bash
git clone https://github.com/hasheramin5-cyber/TermTint.git
cd TermTint
python -m venv .venv
```

Activate:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install editable package and development tools:

```bash
python -m pip install -e ".[dev]"
```

## Run tests

```bash
pytest
```

Coverage:

```bash
pytest --cov=termtint
```

## Lint

```bash
ruff check .
```

Apply supported automatic fixes:

```bash
ruff check . --fix
```

## Benchmarks

```bash
python benchmarks/benchmark.py
```

Benchmarks should be run under comparable environments. Avoid presenting a single local run as a universal performance guarantee.

## Build distributions

```bash
python -m build
```

The source distribution and wheel are written to `dist/`.

## Suggested validation before a pull request

1. Run the full test suite.
2. Run Ruff.
3. Add tests for changed behavior, including relevant edge cases.
4. Check public API compatibility.
5. Update documentation and changelog when behavior changes.
6. Run benchmarks if the change may affect performance.
7. Verify generated distribution contents when changing packaging configuration.

## Contribution workflow

1. Open or review an issue describing the problem.
2. Keep the change focused and consistent with TermTint's small scope.
3. Add or update tests.
4. Update relevant docs.
5. Submit a pull request with a concise explanation and test results.

See the repository's `CONTRIBUTING.md` for the authoritative contribution rules.
