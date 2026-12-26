# yoker-assistant Agent Guide

## Positioning

`yoker-assistant` (PyPI: [yoker-assistant](https://pypi.org/project/yoker-assistant/),
v0.2.0) is a **standalone demo app**: Python owns the email polling/replying
loop and calls yoker as an SDK for the reasoning half. It is **not** a
yoker satellite — it runs its own loop, installs yoker as a plain
dependency, and doubles as a yoker plugin provider (its `md_to_html` tool
is exposed via `__YOKER_MANIFEST__` for any yoker consumer to load).

## Ecosystem ties

- Depends on the yoker SDK: `yoker>=0.13` (see `pyproject.toml`).
- Showcased on the [yoker.dev](https://yoker.dev/) website.
- No other yoker-* ties.

## Standards

Conform to [STANDARDS.md](STANDARDS.md) (local copy; the program master
lives at the program level and is audited from there).

## Runbook

| Task | Target |
|---|---|
| Set up | `make env-dev` |
| Install runtime deps only | `make env-run` |
| Install interpreters | `make install-pythons` |
| Test | `make test` (optional: `TEST=file\|file:test_name`) |
| Test with coverage | `make test-cov` |
| Test all Python versions | `make test-all` |
| Format | `make format` |
| Lint / Typecheck | `make lint` / `make typecheck` |
| Format check (verify-only) | `make format-check` |
| All quality checks | `make check` |
| Run the app | `make run` |
| Build / publish docs | `make docs` / `make docs-view` |
| Build dists | `make build` |
| Pre-publish checks | `make pre-publish` |
| Publish to PyPI | `make publish` (owner-gated) |
| Clean artifacts / everything | `make clean` / `make clean-all` |

## Management

- GitHub repo: `christophevg/yoker-assistant` —
  https://github.com/christophevg/yoker-assistant
- Issues: https://github.com/christophevg/yoker-assistant/issues
- Session continuity: `SESSION.md` (gitignored, not committed).
