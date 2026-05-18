# mq-mcp wiki

Local MCP server experiments and tooling for macOS.

## Pages

- [Installation](Installation) — clone, dependencies, validation
- [MCP Tools](MCP-Tools) — all 13 tools with scope and risk
- [Security Model](Security-Model) — path safety, file update policy, external path allowlist
- [Roadmap](Roadmap) — version history and upcoming work

## Quick start

```bash
git clone https://github.com/MCamner/mq-mcp.git
cd mq-mcp/mq-mcp
uv sync
uv run python bridge.py --tools
```

## Latest release

[0.2.1](https://github.com/MCamner/mq-mcp/releases/tag/0.2.1) — Bridget identity + explicit external path safety
