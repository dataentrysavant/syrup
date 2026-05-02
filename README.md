# Syrup

Local-first, source-grounded memory for agents and human-agent systems.

## Status

This repository is in early development. The initial focus is:

- typed memory objects
- SQLite persistence
- search and context packet generation
- MCP access for external agents

## Development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest
ruff check .
```
