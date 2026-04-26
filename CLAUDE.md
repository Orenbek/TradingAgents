# TradingAgents

## Dependency management

- Use `uv` for Python dependency management in this repository.
- Prefer `uv sync` to create/update the project environment from `pyproject.toml` and `uv.lock`.
- Prefer `uv run ...` to run project commands inside the managed environment.
- Avoid introducing conda-specific setup instructions unless the user explicitly asks for them.

## CLI usage

- Prefer `uv run agents` for the interactive CLI.
- For non-interactive orchestration, prefer `uv run jobs submit ...`, `uv run jobs status ...`, and `uv run jobs result ...`.
- `jobs submit` should return quickly with a `job_id`; completed jobs should expose the generated reports paths in their result payload.
