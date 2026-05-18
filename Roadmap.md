# Roadmap

This roadmap tracks `mq-mcp` from a rough local experiment to a clear, repeatable, and publishable MCP project for macOS.

## v0.1.0 — Public baseline ✓

- Repository, README, LICENSE, CHANGELOG, VERSION, ROADMAP
- GitHub Pages docs folder and `docs/index.html`
- Issue templates and first release

## v0.1.1 — Documentation cleanup ✓

- Fixed README formatting and explained the project scope
- Documented repository layout, local setup, MCP server, and bridge
- Added safety notes and basic development checks

## v0.1.2 — Local validation flow ✓

- Added `scripts/validate.sh` with expected output examples
- Added MCP tool inventory in README
- Added bridge-driven project validation path

## v0.2.0 — Safer MCP server structure ✓

- Added documented MCP safety policy in `docs/security.md`
- Added safety tests for repo-scoped file access and blocked paths
- Added CI validation for shell syntax, Python compilation, and tests
- Restricted `analyze_csv` to repository-root-safe paths

## v0.2.1 — Bridget identity + explicit external path safety ✓

- Added Bridget ASCII face identity (`assets/bridget.txt`)
- Added face trigger to `bridge.py` — zero API cost, local only
- Added Bridget smoke-check to `scripts/validate.sh`
- Added `resolve_allowed_local_file()` — `analyze_guitar_pro`, `open_in_app`, `edit_image` now use explicit allowed path resolution via `MQ_MCP_ALLOWED_PATHS`
- Synced `pyproject.toml` version and fixed placeholder description
- Updated GitHub Pages landing page
- Added 7 tests for `resolve_allowed_local_file()` and `allowed_external_roots()`

## v0.3.0 — Usable macOS MCP toolkit

Goal: make the repo useful beyond a one-off experiment.

- [ ] Add a stable launcher command
- [ ] Add documented MCP server profiles
- [ ] Add setup examples for common MCP clients
- [ ] Add screenshots for installation and usage
- [ ] Add a complete troubleshooting page
- [ ] Add example workflows
- [ ] Add clear upgrade instructions

## Later

- Integrate with `mqlaunch`
- Add a polished terminal menu
- Add MCP profile templates
- Add docs for secure local automation
- Add packaged install flow
- Add demo videos or GIFs
- Publish a stable v1.0 release once setup, validation, docs, and safety boundaries are solid
