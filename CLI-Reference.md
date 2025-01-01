# CLI Reference

```
seck — Sandboxed-LLM file/project analyzer

Usage: seck <COMMAND>

Commands:
  analyze       Analyze a file or directory inside a sandboxed LLM pipeline
  audit         Manage the per-machine audit log (init / verify / tip)
  models        Manage model files (verify SHA3-256 + signature)
  mcp           Run the MCP server over stdio
  web           Serve an HTML report locally (loopback only, strict CSP)
  tui           Open a saved report in the terminal UI (ratatui, no mouse)
  verify-proof  Verify the Lean 4 proof of the IO-boundary theorem builds clean
  pair          Pair a mobile share-target via WireGuard-on-LAN
```

## `seck analyze`

```
seck analyze [PATH]
  --fd <N>             (Unix) read input from inherited FD; conflicts with PATH
  --handle <N>         (Windows) read input from inherited HANDLE
  --sandbox-mode <a|b> default: a — see [[Sandbox Modes]]
  --output <json|terminal>  default: json
  --airgap             default: on — deny any backend that opens a socket
  --fips               default: off — lock crypto to FIPS-203/204/205
```

Common patterns:

```sh
seck analyze ./suspicious_file.py
seck analyze ./project --sandbox-mode=b --output=terminal
seck analyze ./file --fips
exec 7</path/to/target.rs ; seck analyze --fd=7   # GUI integration
```

The path you pass NEVER appears in `seck`'s argv when `--fd` / `--handle` is used. See [[Architecture#fd-handle-handoff]].

## `seck audit`

Manages the per-machine ML-DSA-signed audit log (`~/.local/share/seck/audit/<date>.jsonl`).

```
seck audit init                  Generate device key from passphrase (Argon2id)
seck audit verify [--day=YYYY-MM-DD]  Verify the day's chain end-to-end
seck audit tip                   Print today's chain tip SHA3-256
```

See [[Audit Log]] for the chain shape and what gets signed.

## `seck models`

```
seck models verify <manifest>    Validate manifest signature + each model file
seck models list                 (placeholder) — list cached models
seck models recommend            (placeholder) — show recommended models
```

Manifest format and the host-net download path are documented in [[Models]].

## `seck mcp`

JSON-RPC 2.0 over stdio. Hand-rolled (no SDK). See [[MCP Server]] for the tool catalog (`list_files`, `verify_file_sha3`, `analyze_file`, ...) and the integration playbook for editors / agents.

## `seck web`

```
seck web <report.json>
  --bind 127.0.0.1:0     default — random loopback port
```

axum + strict CSP; loopback-only; single-use token in the URL. See [[Web UI]].

## `seck tui`

```
seck tui <report.json>
```

ratatui no-mouse three-pane viewer (input list / findings / raw JSON). All output goes through `seck-report::sanitize` first. See [[TUI]].

## `seck verify-proof`

```
seck verify-proof
```

Walks up from the binary to find a `proof/` sibling, runs `lake build`, and greps the load-bearing files for `sorry` / `admit`. Requires `lake` on PATH (`brew install elan-init && elan default stable` on macOS).

Output on success:

```
IO-boundary proof builds (no sorry/admit in load-bearing files).
```

See [[IO Boundary Proof]].

## `seck pair`

Brings up a WireGuard endpoint on a LAN/loopback address, displays the pairing bundle as a QR code, prints a SHA3-256 fingerprint for confirm-by-comparison on the mobile.

```
seck pair --bind 127.0.0.1:51820
```

See [[Mobile Pairing]].

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | analysis ran but the LLM flagged risk findings (configurable) |
| 2 | sandbox failure (lockdown didn't apply) |
| 3 | IO boundary violation detected at runtime (canary leak) |
| 64 | usage error (bad flags) |
| 65 | input data error |
| 70 | internal error |
| 77 | permission denied |

## Environment variables

| Var | Effect |
|---|---|
| `SECK_MODEL_PATH` | Override the GGUF model path for the active backend |
| `SECK_BACKEND` | One of `stub`, `llama-cpp`, `ollama`, `mlx` (default: `stub`) |
| `SECK_FIPS` | If set to `1`, equivalent to `--fips` |
| `SECK_PAIR_LAN_IP` | Advertise this IP in `seck pair` bundles (default loopback) |
| `SECK_INFER_BIN` | (macOS Seatbelt) path to the inference binary allow-listed in the profile |
| `SECK_MODEL_DIR` | (macOS Seatbelt) directory allow-listed for read |
| `RUST_LOG` | `tracing-subscriber` filter (`seck=debug`, etc.) |
