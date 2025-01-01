# seck

**Sandboxed-LLM file/project analyzer with a machine-checked IO boundary.**

Run a local LLM (llama.cpp / Ollama / MLX) against a file or directory inside an OS-level sandbox, with a Rust typestate that statically prevents untrusted bytes from ever reaching `argv` / `env` / paths / URLs / DNS — and a Lean 4 proof that the IO boundary holds for every well-typed host/reader program.

No cloud APIs. No telemetry. No network egress during analysis. Post-quantum crypto throughout.

```sh
cargo build --release --workspace
./target/release/seck analyze ./suspicious_file.py
```

## Where to start

- **New user?** → [[Getting Started]]
- **Want to understand the design?** → [[Architecture]]
- **Curious about the security claims?** → [[IO Boundary Proof]] · [[Threat Model]]
- **Plug seck into an editor or agent?** → [[MCP Server]]
- **Cross-platform install?** → [[Platforms Linux]] · [[Platforms macOS]] · [[Platforms Windows]]

## Documentation map

### Concepts
- [[Architecture]] — host / reader split, FD discipline, taint typestate
- [[Sandbox Modes]] — A (single reader), B (capability split), C (container)
- [[IO Boundary Proof]] — the Lean 4 theorem, in plain English
- [[Three Pass Pipeline]] — analyst → auditor → judge, deterministic
- [[Crypto]] — SHA3, SLH-DSA, ML-DSA, ML-KEM, Argon2id
- [[Threat Model]] — what seck defends against, and what it doesn't

### Using seck
- [[Getting Started]] — install, first analysis, reading the report
- [[CLI Reference]] — every subcommand with examples
- [[Backends]] — llama.cpp, Ollama, MLX; uncensored models
- [[Models]] — verify, install, recommend
- [[Web UI]] — `seck web`
- [[TUI]] — `seck tui` (ratatui, no-mouse)
- [[MCP Server]] — `seck mcp`, JSON-RPC over stdio
- [[Audit Log]] — `seck audit init / verify / tip`

### Platforms
- [[Platforms Linux]] — Landlock + seccomp; DBus portal; `.desktop` entries
- [[Platforms macOS]] — Seatbelt SBPL; Seck.app applet; Quick Action
- [[Platforms Windows]] — AppContainer + Job; IExplorerCommand shellext; PowerShell
- [[Mobile Pairing]] — iOS Share Extension + Android share-target over LAN WG

### Operating
- [[Releases]] — reproducible builds, SLH-DSA verification
- [[Reproducing Reports]] — same input ⇒ same bytes
- [[FAQ]]
- [[Contributing]]

## Status at a glance

All 17 implementation plans complete: `v0.1.0-plan01` … `v2.0.0-plan17`. See the [plans directory](https://github.com/pq-cybarg/seck/tree/main/docs/superpowers/plans) for the per-plan breakdown.

## License

Mixed by design — see [[FAQ#license]].

- **BSD-3-Clause** — 25 library crates (typestate, sandbox backends, PQ crypto, audit log, pair, host-net, trace-check, release tooling, etc.). Reusable by any other security project.
- **AGPL-3.0-or-later** — 4 user-facing application crates (`seck-cli`, `seck-reader`, `seck-reader-priv`, `seck-pipeline`). Hosting seck as a SaaS requires sharing your changes.

Vulnerabilities to <resistant@tuta.com> with subject `seck security: …`.
