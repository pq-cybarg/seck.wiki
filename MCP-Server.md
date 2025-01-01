# MCP Server

`seck mcp` runs a Model Context Protocol JSON-RPC 2.0 server over stdio. Hand-rolled; no third-party SDK. Editors, agent frameworks, and orchestrators can use this to drive seck from inside their own session.

```sh
seck mcp
```

Listens on stdin, writes responses to stdout. Errors to stderr.

## Why hand-rolled

Third-party MCP SDKs at the time of writing pull in `tokio` + `serde_json` + the SDK code itself (≥ 5 KLOC). The MCP spec is ~300 lines of JSON-RPC. Hand-rolling is ~600 lines of `seck-mcp` (server + dispatch + tool catalog) with one external dep (`serde_json`). The smaller surface is auditable and ships in releases without an SDK churn lane.

## Tools

| Tool | Args | What it does |
|---|---|---|
| `list_files` | `path: string` | Walk a directory (honoring sandbox limits) and return paths + sizes. |
| `verify_file_sha3` | `path: string`, `sha3_256_hex: string` | Check a file's SHA3-256 against an expected value. |
| `analyze_file` | `path: string`, `sandbox_mode?: "a"\|"b"` | Run a full `seck analyze` on the file and return the JSON report. |
| `audit_tip` | none | Return today's audit-log chain tip. |
| `audit_verify` | `day?: "YYYY-MM-DD"` | Verify the chain for the given day; return the tip. |
| `verify_proof` | none | Run `lake build` on the bundled Lean proof; return the result. |

The tool catalog is dispatched by `crates/seck-mcp/src/dispatch.rs::dispatch`. Six dispatch tests live in `crates/seck-mcp/tests/dispatch.rs`.

## JSON-RPC shape

```jsonc
// → request
{ "jsonrpc": "2.0", "id": 1, "method": "initialize",
  "params": { "protocolVersion": "2024-11-05" } }

// ← response
{ "jsonrpc": "2.0", "id": 1, "result": {
    "protocolVersion": "2024-11-05",
    "capabilities": { "tools": {} },
    "serverInfo": { "name": "seck", "version": "0.1.0" }
  } }

// → request
{ "jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {} }

// ← response
{ "jsonrpc": "2.0", "id": 2, "result": {
    "tools": [
      { "name": "verify_file_sha3", "description": "…", "inputSchema": { … } },
      …
    ]
  } }

// → request
{ "jsonrpc": "2.0", "id": 3, "method": "tools/call",
  "params": { "name": "verify_file_sha3",
              "arguments": { "path": "/etc/hosts",
                             "sha3_256_hex": "abc…" } } }

// ← response
{ "jsonrpc": "2.0", "id": 3, "result": {
    "content": [ { "type": "text", "text": "OK — file matches" } ]
  } }
```

## Integrating

### Claude Code

Add to `~/.config/claude-code/config.json` (or via `claude mcp add`):

```json
{
  "mcpServers": {
    "seck": {
      "command": "seck",
      "args": ["mcp"]
    }
  }
}
```

Then Claude Code can ask "verify the SHA3 of `/path/to/X`" and the response is a single `tools/call` round-trip.

### Other clients

Any MCP client that supports the stdio transport. Spawn `seck mcp` as a subprocess; pipe its stdin/stdout to your JSON-RPC layer.

## Security properties

- **No shell-out for paths.** Every tool that takes a `path` argument resolves it through `seck-host-unsafe::open_target` (the same `openat2(RESOLVE_NO_SYMLINKS)` path resolver the analyze path uses). The path string itself never reaches a shell.
- **No HTML/terminal sanitizer escape.** Tool outputs are plain text; the client renders them however it wants. seck's MCP server returns escaped JSON; the rendering is the client's concern.
- **No network egress.** The MCP server is stdio-only. There is no socket. `--airgap` is implicit.
- **`analyze_file` reuses the sandbox.** Calling `analyze_file` via MCP spawns the same fork+exec sandboxed reader path the CLI uses. The MCP server is just a JSON-RPC frontend over the existing pipeline.

## See also

- [[Architecture]] — what `analyze_file` actually does
- [[Audit Log]] — `audit_tip` / `audit_verify` semantics
- [[CLI Reference#seck-mcp]]
