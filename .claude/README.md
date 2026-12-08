# Claude Code setup for Strix

A curated subset of [everything-claude-code](https://github.com/affaan-m/everything-claude-code)
(MIT, see `ECC-LICENSE`), picked for a Python 3.12 / `uv` / pytest security tool.
Only plain markdown is copied: no ECC hooks, Node scripts or `npx` installers.

| Folder | Contents |
|--------|----------|
| `agents/` | planner, architect, code-reviewer, python-reviewer, security-reviewer, tdd-guide, silent-failure-hunter, pr-test-analyzer, build-error-resolver, refactor-cleaner, code-explorer |
| `commands/` | `/plan`, `/code-review`, `/python-review`, `/build-fix`, `/test-coverage`, `/refactor-clean`, `/checkpoint` |
| `skills/` | python-patterns, python-testing, tdd-workflow, verification-loop, security-review, search-first |
| `rules/` | `common/` (always loaded) and `python/` (loaded for `*.py`) |

Project commands: `uv run pytest`, `make check-all` (ruff, mypy, bandit). See `../AGENTS.md`.

To pull a newer version, copy the same files from the upstream repo and re-check them.
Edited locally: `rules/common/agents.md` (installed agent list) and
`skills/tdd-workflow/SKILL.md` (runner fixed to `uv run pytest`).
