# Release and Publishing

This page describes the repository's documented PyPI Trusted Publishing workflow. Verify the current workflow files and PyPI configuration before creating a release.

## Trusted Publishing

PyPI Trusted Publishing uses GitHub Actions identity through OpenID Connect (OIDC), avoiding the need to store a long-lived PyPI API token in repository secrets.

## Publisher configuration

The repository's publishing guide specifies these values:

| Field | Value |
|---|---|
| PyPI project | `termtint` |
| GitHub owner | `hasheramin5-cyber` |
| Repository | `TermTint` |
| Workflow | `.github/workflows/publish.yml` |
| Environment | `pypi` |

Configure the matching publisher in PyPI and create the `pypi` environment in the GitHub repository settings.

## Release preparation

Before publishing:

1. Confirm the intended version and compatibility impact.
2. Update version metadata wherever the project maintains it.
3. Update `CHANGELOG.md`.
4. Run tests and lint checks.
5. Build and inspect the wheel and source distribution.
6. Confirm the publishing workflow and environment configuration.

## Build artifacts

```bash
python -m build
```

Inspect the contents of `dist/` before release.

## Publish

The repository's documented process uses a GitHub Release/tag to trigger the publishing workflow. Follow the exact trigger conditions in the current `.github/workflows/publish.yml`; do not assume that every push publishes a package.

## Post-release verification

- Confirm the GitHub Release and tag.
- Confirm the expected version appears on PyPI.
- Install the published package in a clean environment.
- Run a minimal import and output smoke test.
- Check that package metadata, README, license, and distribution files are correct.

## Release integrity

The Git tag, source tree, built artifacts, and PyPI upload should correspond to the same release. Treat a successful workflow as necessary evidence, not a substitute for checking the published package.
