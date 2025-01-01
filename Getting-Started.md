# Getting Started

End-to-end: install seck, analyze your first file, read the report.

## 1. Prerequisites

- A Unix-like OS: Linux ≥ 5.13, macOS ≥ 12, or Windows 10 ≥ 19041 (or WSL2).
- A Rust toolchain (≥ 1.85 / Edition 2024). The easiest way: <https://rustup.rs>.
- Optional but recommended: a local LLM backend (covered in [[Backends]]). seck ships a deterministic stub backend so you can run it with no model installed.

## 2. Build from source

```sh
git clone https://github.com/pq-cybarg/seck.git
cd seck
cargo build --release --workspace
```

This produces the binaries under `target/release/`:

| Binary | Purpose |
|---|---|
| `seck` | the user-facing CLI |
| `seck-reader` | in-sandbox process (spawned by `seck analyze`) |
| `seck-reader-priv` | inference half of Approach B |
| `seck-trace-check` | runtime IO-boundary auditor |
| `seck-release-sign` / `seck-verify-release` | reproducible-release tools |

You won't run the reader binaries directly — `seck analyze` fork+execs them.

## 3. First analysis

```sh
./target/release/seck analyze ./README.md
```

The default backend is the **stub** — it produces a fixed deterministic JSON report so you can prove the wiring end-to-end without a model installed. To plug a real backend in, see [[Backends]].

A successful run prints a JSON report:

```json
{
  "version": "0.1.0",
  "invocation": {
    "nonce_sha3_256": "eba742f2…",
    "sandbox_mode": "A",
    "backend": "stub",
    "deterministic": true,
    "temperature": 0.0,
    "seed": 42
  },
  "inputs": [{ "path": "README.md", "sha3_256": "…", "size": 1024, "type": "text" }],
  "findings": [],
  "sandbox_attestation": {
    "platform": "macos",
    "sandbox_mode": "A",
    "profile_sha3_256": "e605e3aee…"
  }
}
```

The fields are described in [[CLI Reference#analyze-json-schema]].

## 4. Pretty output

```sh
seck analyze ./project --output=terminal
```

Renders the same report via the sanitizer in `seck-report::renderer::render_terminal`, which strips ANSI / OSC 8 / BiDi / ZWJ before any byte reaches your terminal.

## 5. Save and replay later

```sh
seck analyze ./project --output=json > report.json
seck tui  report.json   # three-pane ratatui browser
seck web  report.json   # serves localhost-only HTML with strict CSP
```

See [[TUI]] and [[Web UI]].

## 6. Try the two-process split

```sh
seck analyze ./project --sandbox-mode=b
```

This fork+execs `seck-reader` (sees bytes) AND `seck-reader-priv` (runs inference, no `seck-taint` dep). Same report — `sandbox_mode` is `B` instead of `A`. See [[Sandbox Modes]] for the architectural reason.

## 7. Verify the Lean proof

Install Lean 4 (e.g. `brew install elan-init && elan default stable`), then:

```sh
seck verify-proof
```

Should print:

```
IO-boundary proof builds (no sorry/admit in load-bearing files).
```

See [[IO Boundary Proof]] for what the theorem actually says.

## 8. Set up the audit log

```sh
seck audit init                     # generates an ML-DSA-65 device key
seck audit tip                      # show the current hash-chain tip
seck audit verify                   # verify the chain from genesis
```

Every `seck analyze` invocation appends a hash-chained, ML-DSA-signed record to `~/.local/share/seck/audit.log`. See [[Audit Log]].

## Where next

- The full subcommand surface: [[CLI Reference]]
- Pluggable LLMs: [[Backends]]
- Integrating with editors / agents: [[MCP Server]]
- Platform-specific install + GUI hooks: [[Platforms Linux]] · [[Platforms macOS]] · [[Platforms Windows]]
