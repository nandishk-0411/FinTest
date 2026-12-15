# Repository structure and conventions

## Layout

| Path | Purpose |
|---|---|
| `src/` | Application and agent code |
| `tests/` | Tests, mirroring `src/` |
| `data/` | Small sample/fixture datasets only (no secrets, no large files) |
| `docs/` | Architecture and usage docs |

## Naming

- Python files, modules, functions: `snake_case`; classes: `PascalCase`.
- Test files: `tests/test_<module>.py`.
- Agents live in `src/agents/`, one module per agent, named `<role>_agent.py`.

## Branching

- `main` is protected by convention: change it only through pull requests.
- Branch names: `<type>/<short-description>`, where type is `feat`, `fix`, `docs`, `test` or `chore`.
- Open one PR per issue and reference it with `Closes #<n>`.

## Commits

- Imperative, present-tense subject under 72 characters (e.g. `Add data ingestion module`).
- Keep commits focused; do not commit secrets or `.env` files.
