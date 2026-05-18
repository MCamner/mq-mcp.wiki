# Security Model

`mq-mcp` is local-first and experimental. All tools run on your own machine. No data is sent anywhere except OpenAI API calls made by the bridge.

## Two-tier path model

Tools are split into two resolver categories:

### Repo-scoped (`resolve_repo_file`)

Accepts only repo-relative paths. Raises `ValueError` if the resolved path falls outside `REPO_ROOT`.

Tools: `read_repo_file`, `list_repo_files`, `search_repo`, `git_diff`, `analyze_csv`, `update_repo_file`

### Allowed-path (`resolve_allowed_local_file`)

Accepts repo-relative or absolute paths. External paths must be within a directory listed in `MQ_MCP_ALLOWED_PATHS`. Raises `ValueError` on traversal outside all allowed roots.

Tools: `analyze_guitar_pro`, `open_in_app`, `edit_image`

## Configuring external access

Set `MQ_MCP_ALLOWED_PATHS` in `mq-mcp/.env` as a colon-separated list of absolute directories:

```bash
MQ_MCP_ALLOWED_PATHS="/Users/you/Music:/Users/you/Pictures"
```

Leaving it unset restricts those tools to the repo root. See `.env.example` for the full template.

## Tool safety matrix

| Tool | Access | Write | Notes |
| --- | --- | --- | --- |
| `get_system_resources` | Local system | No | CPU, memory, disk |
| `read_repo_file` | Repo root | No | Scoped to repo |
| `list_repo_files` | Repo root | No | Scoped to repo |
| `search_repo` | Repo root | No | git grep, read-only |
| `git_status` | Git metadata | No | Read-only |
| `git_diff` | Git metadata | No | Read-only |
| `validate_project` | Local command | No | Runs validate.sh |
| `update_repo_file` | Repo root | Yes | Exact replacement only, no auto-commit |
| `analyze_csv` | Repo root | No | CSV analysis |
| `analyze_guitar_pro` | Repo + MQ_MCP_ALLOWED_PATHS | No | Guitar Pro analysis |
| `open_in_app` | Repo + MQ_MCP_ALLOWED_PATHS | No | Opens file externally |
| `edit_image` | Repo + MQ_MCP_ALLOWED_PATHS | Yes | Writes edited output |
| `run_mqlaunch` | Local command | Potentially | Review before use |

## File update policy

`update_repo_file` is intentionally limited:

- Only writes inside the repository root
- Only updates allowed text-like files (`.md`, `.txt`, `.py`, `.sh`, `.toml`, `.yaml`, `.yml`, `.json`, `.html`, `.css`, `.js`)
- Blocks `.env`, `.env.local`, `.envrc`, `uv.lock`
- Blocks paths inside `.git`, `.venv`, `__pycache__`, `node_modules`
- Requires non-empty `old_text`
- Refuses if no exact match is found
- Refuses if the match appears more than once
- Never commits changes automatically

## Git policy

The bridge may inspect Git state and show diffs. It does not:

- Run arbitrary shell commands
- Commit automatically
- Push automatically
- Delete files without explicit human review

## Validation

```bash
./scripts/validate.sh
uv --directory mq-mcp run pytest ../tests -v
```

## Safe workflow

1. Inspect — read files, check git status
2. Propose — bridge suggests changes
3. Update — exact text replacement only
4. Diff — bridge shows what changed
5. Review — human reads the diff
6. Commit — human decides when to commit
