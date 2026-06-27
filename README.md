# bump-version (test harness)

Sandbox to verify the **Bump Version** workflows before moving them to
[`browserstack/mcp-server`](https://github.com/browserstack/mcp-server) and
`browserstack/remote-mcp-server`.

Mirrors the mcp-server version layout:

| File | Field bumped |
|------|--------------|
| `package.json` | top-level `version` |
| `package-lock.json` | top-level `version` + `packages[""].version` |
| `server.json` | `packages[0].version` (the `1.0.0` top-level is the schema version — left alone) |

## Workflows

- **Bump Version** (`bump-version.yml`) — bumps this package's own version across all three files and opens a PR. Mirrors mcp-server PR #326.
- **Bump @browserstack/mcp-server Dependency** (`bump-mcp-dependency.yml`) — bumps the `@browserstack/mcp-server` dependency and opens a PR. Mirrors remote-mcp-server PR #74.

Both are `workflow_dispatch` only. Run from the Actions tab or:

```bash
gh workflow run bump-version.yml -f bump=patch
gh workflow run bump-mcp-dependency.yml -f version=1.2.25
```
