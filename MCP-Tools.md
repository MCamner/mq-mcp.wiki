# MCP Tools

All tools exposed by `mq-mcp/server.py` via FastMCP.

## Tool catalog

| Tool | Scope | Risk | Notes |
| --- | --- | --- | --- |
| `get_system_resources` | system | read-only | CPU, memory, disk via psutil |
| `read_repo_file` | repo files | read-only | Path-sandboxed to REPO_ROOT |
| `list_repo_files` | repo tree | read-only | Excludes .git, .venv, __pycache__ |
| `search_repo` | repo text | read-only | Uses `git grep -n` |
| `git_status` | git | read-only | Branch, status, last 5 commits |
| `git_diff` | git | read-only | Full diff or per-file diff |
| `analyze_csv` | repo files | read-only | Reads CSV with pandas |
| `analyze_guitar_pro` | repo + MQ_MCP_ALLOWED_PATHS | read-only | Parses GP3/GP4/GP5 files |
| `update_repo_file` | repo files | write | Exact-match replace, no auto-commit |
| `edit_image` | repo + MQ_MCP_ALLOWED_PATHS | write | rotate, grayscale — overwrites in place |
| `validate_project` | scripts | execution | Runs `scripts/validate.sh` (timeout 60s) |
| `run_mqlaunch` | shell | execution | Opens mqlaunch.sh in a new Terminal window |
| `open_in_app` | repo + MQ_MCP_ALLOWED_PATHS | execution | Opens file with macOS `open` command |

## Safety tiers

| Tier | Tools |
| --- | --- |
| Read-only | get_system_resources, read_repo_file, list_repo_files, search_repo, git_status, git_diff, analyze_csv, analyze_guitar_pro |
| Write | update_repo_file, edit_image |
| Execution | validate_project, run_mqlaunch, open_in_app |

## Path security

**Repo-scoped tools** (`read_repo_file`, `update_repo_file`, `git_diff`, `analyze_csv`) use `resolve_repo_file()` — raises `ValueError` on any path outside the repository root.

**Allowed-path tools** (`analyze_guitar_pro`, `open_in_app`, `edit_image`) use `resolve_allowed_local_file()` — accepts repo-relative or absolute paths within `MQ_MCP_ALLOWED_PATHS`. Raises `ValueError` on traversal outside all allowed roots.

See [Security Model](Security-Model) for full policy details.

## update_repo_file restrictions

- Only writes inside the repository root
- Allowed suffixes: `.md` `.txt` `.py` `.sh` `.toml` `.yaml` `.yml` `.json` `.html` `.css` `.js`
- Blocked files: `.env`, `.env.local`, `.envrc`, `uv.lock`
- Blocked directories: `.git`, `.venv`, `__pycache__`, `node_modules`
- Requires non-empty `old_text`
- Refuses if no exact match found
- Refuses if match appears more than once
- Never commits automatically
