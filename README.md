# MCP Perforce Server

[![npm version](https://badge.fury.io/js/mcp-perforce-server.svg)](https://www.npmjs.com/package/mcp-perforce-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue)](https://www.typescriptlang.org/)
[![MCPAmpel](https://img.shields.io/endpoint?url=https://mcpampel.com/badge/iPraBhu/mcp-perforce-server.json)](https://mcpampel.com/repo/iPraBhu/mcp-perforce-server)

**Connect AI coding assistants to Perforce Helix Core (P4) using the Model Context Protocol (MCP).** Inspect depots, review changelists, search source code, and understand workspace state from Cursor, Claude Desktop, or other compatible MCP clients.

Built with TypeScript, this open-source server provides 59 MCP tools, structured JSON responses, and read-only defaults. It uses the existing Perforce CLI and respects your Perforce account permissions.

[Quick start](#quick-start) · [Example prompts](#example-prompts) · [Client configuration](MCP_CONFIG_EXAMPLES.md) · [Tool catalog](AGENTS.md) · [npm package](https://www.npmjs.com/package/mcp-perforce-server)

## Why use a Perforce MCP server?

- **Code review:** inspect changelists, diffs, file history, and associated jobs without manually collecting context.
- **Code discovery:** search depot paths and retrieve relevant file content for AI-assisted development.
- **Workspace diagnostics:** identify opened files, recent changes, and sync drift.
- **Controlled access:** start with write operations and deletion blocked; enable additional capabilities only when needed.

## Example prompts

After configuring your MCP client, try these requests using paths and changelist numbers you are authorized to access:

| Ask your AI assistant | Relevant MCP tool |
| --- | --- |
| Summarize changelist 12345 and explain its diff. | `p4_change_inspect` |
| Show my workspace status and opened files. | `p4_workspace_snapshot` |
| Find references to a symbol under //depot/project/... | `p4_search_inspect` |
| Explain the history of this depot file. | `p4_file_inspect` |
| Compare the sync state of two depot paths. | `p4_path_synccheck` |

## What It Provides

- 59 MCP tools across repository inspection, file operations, changelists, reviews, jobs, labels, streams, analytics, and compliance.
- Dual transport support: stdio (IDE/CLI) and SSE (HTTP server for web clients).
- Safe-by-default runtime behavior:
  - `P4_READONLY_MODE=true`
  - `P4_DISABLE_DELETE=true`
- Batch-capable inputs for the tool surface where native `p4` supports multi-target usage.
- MCP-specific composite helpers that reduce round trips for common review and search workflows.
- Structured responses with `ok`, `result`, optional `error`, optional `warnings`, and `configUsed`.
- MCP clients see underscore-safe tool names, for example `p4_changes`.
- Incoming calls also accept the historical dotted names, for example `p4.changes`.

## Highlighted Workflows

The server includes higher-level helpers on top of raw `p4` commands.

- `p4.review.bundle`: pending review changelists with optional details and reviewers
- `p4.change.inspect`: `describe` + `fixes` + `reviews` + optional diff + optional file history
- `p4.path.synccheck`: drift and sync-state analysis between two depot paths
- `p4.file.inspect`: per-file metadata, history, optional content, and optional blame
- `p4.workspace.snapshot`: workspace info, status, optional config, opened files, and recent changes
- `p4.search.inspect`: grouped search results with optional file metadata and content previews
- `p4.review.prepare`: explicit or discovered changelists prepared into review-ready bundles

## Install

```bash
npm install -g mcp-perforce-server
```

Requirements:

- Node.js 18+
- Perforce CLI available as `p4` or `p4.exe`
- Valid Perforce environment via `.p4config` or MCP `env`

## Quick start

1. Install the Perforce CLI and ensure `p4` is on `PATH`.
2. Configure your Perforce connection and authenticate using your organization's approved method (for example, `p4 login` where supported). Verify access with `p4 info`.
3. Add the server to your MCP client.
4. Start in the default safe profile before enabling any write-capable tools.

Example `.p4config`:

```ini
P4PORT=ssl:perforce.example.com:1666
P4USER=your-username
P4CLIENT=your-workspace-name
```

Example MCP config using the globally installed server:

```json
{
  "mcpServers": {
    "perforce": {
      "command": "mcp-perforce-server"
    }
  }
}
```

Example MCP config with explicit connection settings (authenticate separately; do not commit credentials):

```json
{
  "mcpServers": {
    "perforce": {
      "command": "mcp-perforce-server",
      "env": {
        "P4PORT": "ssl:perforce.example.com:1666",
        "P4USER": "your-username",
        "P4CLIENT": "your-workspace-name",
        "P4_READONLY_MODE": "true",
        "P4_DISABLE_DELETE": "true"
      }
    }
  }
}
```

Windows local-repo example:

```json
{
  "mcpServers": {
    "perforce": {
      "command": "node",
      "args": ["C:\\Tools\\git-projects\\mcp-perforce-server\\dist\\server.js"]
    }
  }
}
```

## Transport Modes

The server supports two transport modes:

### Stdio Transport (Default)

Standard input/output transport for IDE and CLI integration. Each MCP client spawns its own server process.

**Best for:**
- VS Code, Cursor, Claude Desktop integration
- CLI tools and local automation
- Single-user workflows
- Process-isolated security model

```bash
# Default mode (no flag needed)
mcp-perforce-server
```

### SSE Transport (HTTP Server)

Server-Sent Events transport runs an HTTP server for web-based clients.

**Best for:**
- Web dashboards and analytics UIs
- Team collaboration tools
- Centralized deployments
- Multi-user environments
- API integrations

```bash
# Start SSE server
mcp-perforce-server --transport=sse

# With custom configuration
MCP_SSE_PORT=8080 MCP_SSE_ENABLE_AUTH=true mcp-perforce-server --transport=sse
```

**SSE Configuration:**

| Variable | Default | Description |
|---|---|---|
| `MCP_SSE_PORT` | `3000` | HTTP server port |
| `MCP_SSE_HOST` | `0.0.0.0` | Server bind address |
| `MCP_SSE_PATH` | `/mcp` | SSE endpoint path |
| `MCP_SSE_CORS_ORIGIN` | `*` | CORS allowed origins |
| `MCP_SSE_ENABLE_AUTH` | `false` | Enable token authentication |
| `MCP_SSE_AUTH_TOKEN` | _(empty)_ | Bearer token for auth |

**SSE Endpoints:**
- Main: `GET http://localhost:3000/mcp`
- Health: `GET http://localhost:3000/health`
- Post: `POST http://localhost:3000/mcp`

**Production SSE Example:**

```bash
export MCP_SSE_ENABLE_AUTH=true
export MCP_SSE_AUTH_TOKEN="your-secret-token"
export MCP_SSE_CORS_ORIGIN="https://your-dashboard.com"
export P4_READONLY_MODE=true
mcp-perforce-server --transport=sse
```

**📘 For complete SSE deployment guide, see [SSE_SETUP_GUIDE.md](SSE_SETUP_GUIDE.md)**

Quick references:
- [MCP Configuration Examples](MCP_CONFIG_EXAMPLES.md) - Quick config snippets
- [SSE Setup Guide](SSE_SETUP_GUIDE.md) - Comprehensive deployment guide with Docker, Kubernetes, and production examples

## Safety Model

The default runtime profile is conservative.

| Setting | Default | Effect |
|---|---|---|
| `P4_READONLY_MODE` | `true` | Blocks write-capable tools. |
| `P4_DISABLE_DELETE` | `true` | Blocks `p4.delete` even when write mode is enabled. |

Write-capable tools include:

- `p4.add`, `p4.edit`, `p4.delete`, `p4.revert`, `p4.sync`
- `p4.changelist.create`, `p4.changelist.update`, `p4.changelist.submit`, `p4.submit`
- `p4.resolve`, `p4.shelve`, `p4.unshelve`
- `p4.copy`, `p4.move`, `p4.integrate`, `p4.merge`

## Tool Surface

Major categories:

- Repository and workspace inspection
- File operations and diffing
- Changelists and submissions
- Merge, shelving, and resolve flows
- Search and discovery
- Review and workflow composites
- Users, clients, streams, labels, jobs, and fixes
- Compliance, audit, and operational diagnostics

Notable native parity improvements:

- Batch-style inputs for commands such as `sync`, `opened`, `filelog`, `annotate`, `grep`, `files`, `dirs`, `print`, `fstat`, `sizes`, `have`, `users`, `streams`, `jobs`, and `fixes`
- Expanded native flag coverage for tools such as `sync`, `interchanges`, `fstat`, `files`, `dirs`, `streams`, `clients`, `labels`, `jobs`, and `sizes`
- Support for both workspace-facing and depot-to-depot diffing via `p4.diff` and `p4.diff2`

## Configuration

Most installations only need a small set of variables.

| Variable | Default | Purpose |
|---|---|---|
| `P4_READONLY_MODE` | `true` | Keep the server read-only by default. |
| `P4_DISABLE_DELETE` | `true` | Prevent delete operations unless explicitly enabled. |
| `P4CONFIG` | `.p4config` | Config file name used during upward discovery. |
| `P4_PATH` | `p4` / `p4.exe` | Custom path to the Perforce CLI. |
| `P4_PERFORMANCE_MODE` | `fast` | Preset: `fast`, `balanced`, `secure`. |
| `P4_WORKFLOW_CONCURRENCY` | `6` | Max concurrent subcalls for composite tools. |
| `P4_RESPONSE_CACHE` | `true` | Enable read-response caching. |
| `P4_RESPONSE_CACHE_TTL_MAP` | unset | Per-tool cache TTL overrides. |
| `LOG_LEVEL` | `warn` | Server log level. |

Perforce connection variables:

- `P4PORT`
- `P4USER`
- `P4CLIENT`
- `P4PASSWD`
- `P4CHARSET`
- `P4COMMANDCHARSET`
- `P4LANGUAGE`

For full configuration tables and examples, see:

- [PERFORCE_SETUP.md](PERFORCE_SETUP.md)
- [MCP_CONFIG_EXAMPLES.md](MCP_CONFIG_EXAMPLES.md)

## Development

```bash
npm install
npm run build
npm test
npm run test:integration
```

Current verification baseline:

- `npm run build`
- `npm test`
- `npm run test:integration`

## Documentation

- **SSE Transport Setup**: [SSE_SETUP_GUIDE.md](SSE_SETUP_GUIDE.md) - Complete guide for HTTP/web deployments
- Tool catalog and descriptions: [AGENTS.md](AGENTS.md)
- Docs index: [docs/README.md](docs/README.md)
- Perforce setup: [PERFORCE_SETUP.md](PERFORCE_SETUP.md)
- MCP client config examples: [MCP_CONFIG_EXAMPLES.md](MCP_CONFIG_EXAMPLES.md)
- Publishing workflow: [PUBLISHING.md](PUBLISHING.md)
- Release notes draft: [RELEASE_NOTES.md](RELEASE_NOTES.md)

## Troubleshooting

- **Server does not start:** verify `node --version`, `p4 -V`, and that both executables are available to the MCP client. GUI applications may inherit a different PATH from your terminal.
- **Authentication or connection fails:** check `p4 info` and your login status using your approved Perforce authentication method.
- **Write operation blocked:** this is expected with the default read-only profile. Review the safety model before enabling writes.
- **Remote deployment:** restrict network access, enable authentication, configure allowed origins, and use TLS. Do not expose the default unauthenticated SSE listener publicly.

## Feedback and contributions

Found a bug, missing P4 command, or useful workflow? [Open an issue](https://github.com/iPraBhu/mcp-perforce-server/issues/new) with your client, operating system, and a sanitized reproduction. Pull requests are welcome. Never include credentials or proprietary depot content in public reports.

If this project helps your team, consider starring the repository so others can discover it.

## License

MIT
