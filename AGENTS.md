# Agent guide: Patent Plugin

Read-only plugin for searching U.S. patent applications in the USPTO Open Data Portal. See [`README.md`](README.md).

## Commands

- Tests: `python3 -m unittest discover -s plugins/uspto-patent-research/tests -v`
- Self-test: `python3 plugins/uspto-patent-research/server/uspto_mcp_server.py --self-test`

## Rules

- Public repository: never commit secrets, tokens or personal data.
- Keep every tool read-only.
- The API key comes from `USPTO_ODP_API_KEY`: never write it to a file.

## Folders

- `assets/`: Images used by the README.
- `plugins/`: The plugin that is shipped to users.

Each has its own `AGENTS.md`, as do their subfolders.

No `AGENTS.md` goes inside these folders:

- `plugins/uspto-patent-research/`: shipped to users as the plugin package.
