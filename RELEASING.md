# Releasing

A release is a tag push. `.github/workflows/publish.yml` builds the sdist and
wheel and uploads them to PyPI through
[Trusted Publishing](https://docs.pypi.org/trusted-publishers/): PyPI trusts
the workflow's identity directly, so no API token exists anywhere.

## Before you tag

1. Both suites green: `pytest -m "not gui" -q`, then `pytest -m gui -q` on a
   quiet desktop (foreground contention fails specs that are not wrong).
2. `ruff check src tests`, `ruff format --check src tests`, and
   `mypy --ignore-missing-imports src/pytest_uia` clean.
3. `__version__` in `src/pytest_uia/__init__.py` is the version being shipped;
   the workflow refuses a tag that disagrees with it.
4. `CHANGELOG.md`'s top section is `## <version> - <date>` with today's date.

## Publish

Bump `__version__` and retitle the CHANGELOG's top section in the same commit,
then:

```powershell
git push origin main
git tag -a v0.9.0 -m "0.9.0"
git push origin v0.9.0
```

`gh run watch` shows the rest. Versions that reach PyPI are permanent;
re-uploading an existing one is refused.

## After publishing

Cut a GitHub release from the `CHANGELOG.md` section and verify the published
wheel in a fresh virtual environment (`pip install pytest-uia`).

## One-time setup (already configured)

On PyPI, under **Account settings > Publishing**, `pytest-uia` uses a GitHub
Trusted Publisher targeting owner `HuzPro`, repository `pytest-uia`, workflow
`publish.yml`, environment `pypi`. No API token is stored anywhere.
