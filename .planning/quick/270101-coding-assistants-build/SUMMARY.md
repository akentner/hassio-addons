---
status: complete
---

# Fix the coding-assistants 1.3.3.23 image build

- better-sqlite3 13 ships prebuilds and its implicit `node-gyp rebuild` is a no-op: the script is approved for
  13.2.0 and forced to compile (`npm_config_force_build=1`). Approval alone does not produce the `.node` file.
- MCP2ZigBee2MQTT pinned to commit d6aee7f, installed with `npm ci`.
- Renovate had bumped only the version for codex (0.180.0) and hc-tui (0.1.66); pins synced.
- Verified: local image build, `verify-coding-assistants.sh all` passed.
- Open: HA webhook 403 is rejected by Cloudflare Access since 2026-11-26 (outside the repo).
