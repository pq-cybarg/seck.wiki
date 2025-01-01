# FAQ

### Does seck need a GPU?

No. It needs a local LLM backend. The stub backend (default) has no GPU dep and just returns canned JSON — useful for testing the pipeline. For real analysis: llama.cpp runs on CPU (slow), Ollama is whatever Ollama uses, MLX needs Apple Silicon. See [[Backends]].

### Does seck phone home?

No. Zero telemetry. There is no `socket()` call anywhere in the analysis path; the seccomp filter (Linux) / Seatbelt profile (macOS) / AppContainer (Windows) actively block one. The only crate that makes network requests is `seck-host-net` (downloading model files), and it runs on the host, not in the sandbox, and only against the manifest's allowlist.

### Why not use Docker?

Approach C (the rootless podman variant) does exactly that — see [[Sandbox Modes]]. We chose to also ship the OS-native sandbox (Approach A) because:
1. No daemon to install or trust.
2. Smaller TCB than a full container runtime.
3. The Lean proof models the OS-syscall surface directly; podman would add a layer the proof would have to model separately.

### Why three LLM passes instead of one?

Because a single-pass LLM read of attacker-controlled bytes is the canonical prompt-injection surface. Three passes with different system prompts and per-pass seeds is defense-in-depth. See [[Three Pass Pipeline]].

### Why "heretic" / uncensored models?

seck is asked to analyze malware, exploit code, security samples. A heavily-RLHF'd general-purpose model will refuse to describe them. The uncensored lineage handles the use case; the three-pass pipeline + nonce-delimited prompts add the safety layer. See [[Models]].

### Can I use Claude / GPT-4 / Gemini?

Not in the analysis path. Cloud APIs require keys, terms-of-service, and (most importantly) violate the "no network egress" property of the sandbox. The Lean proof says no `netConn` — Claude API access would invalidate that.

If you want LLM-driven *consumption* of seck reports (e.g., "summarize today's findings"), use the [[MCP Server]] from your client of choice. The client makes the API call; seck stays local.

### Does seck work offline?

Yes. Once a model is on disk, seck never opens a socket. `--airgap` is the default and is enforced by the sandbox profile.

### Does it work on Windows?

The sandbox, the IExplorerCommand shellext, the C++/MSIX build chain — all green on `windows-2022` CI. The CLI dispatch for `--handle=<N>` to the Windows orchestrator isn't fully wired in `seck-cli` yet; running `seck analyze` on Windows currently bails with a Plan-16-stub message. Use WSL2 for end-to-end until that lands. See [[Platforms Windows]].

### Why post-quantum crypto for an offline tool?

The audit log is a long-lived artifact. Records signed today need to remain verifiable in 10–20 years, by which time large-scale quantum computers may be able to break Ed25519 / RSA-2048. ML-DSA-65 / SLH-DSA / ML-KEM are NIST's chosen PQ algorithms and have published security proofs. The size cost (kilobytes per signature) is irrelevant for the audit-log use case. See [[Crypto]].

### What if the model lies in the report?

That's why the report is structured (JSON schema, evidence quotes, file-anchored findings) rather than free-form. The auditor pass specifically looks for the analyst making claims without evidence quotes. The judge pass drops anything unsupported. None of this is formally proved — it's defense-in-depth on top of the IO boundary. See [[Three Pass Pipeline]].

### Why Lean 4 specifically?

Lean's tactic-driven proof style is well-suited to inductive proofs over short grammars (our `Effect` type is 5 constructors). Coq, Isabelle, or F* could prove the same thing. Lean was chosen because the proof fits in ~150 lines and the toolchain installs via a single command (`brew install elan-init`). See [[IO Boundary Proof]].

### Can I run seck in a CI pipeline?

Yes. The reports are JSON; pipe them through `jq` to extract findings; gate on findings categories. `seck` exits non-zero if the analysis itself errors or, optionally, if the LLM flagged a high-risk finding. See [[CLI Reference#exit-codes]].

### How do I reproduce a report from yesterday?

```sh
# 1. find the nonce
jq '.invocation.nonce_sha3_256' yesterday-report.json
# (this is SHA3(nonce), not the nonce itself — the nonce is one-shot.)

# 2. recover the original inputs (same file paths + bytes)
# 3. SECK_RUN_NONCE=<the actual 32-byte hex> seck analyze ./...
```

The audit log records the SHA3(nonce) but not the nonce itself — so you can prove the report was produced by a particular nonce, but you can't replay it without keeping the nonce somewhere. For replay use cases set `SECK_RUN_NONCE` explicitly. See [[Reproducing Reports]].

### What does the project name mean?

It's "scan" with the spelling rearranged so it doesn't collide with a hundred other tools. No deep meaning.

### Who maintains this?

The repository is at https://github.com/pq-cybarg/seck. Issues and PRs welcome. Security to <resistant@tuta.com>.

### License

Mixed by design.

- **BSD-3-Clause** — 25 library crates: typestate (`seck-taint`, `seck-fd`), sandbox backends (`seck-sandbox`, `seck-host-unsafe`), PQ crypto (`seck-crypto`, `seck-mem-hard`), hash-chained audit log (`seck-audit`), mobile pairing (`seck-pair`), quarantined downloader (`seck-host-net`), runtime trace audit (`seck-trace-check`), release tooling (`seck-release-sign`, `seck-verify-release`), and the rest of the supporting infrastructure including the host orchestrator, backend dispatcher, and MCP/Web/TUI/portal frontends.
- **AGPL-3.0-or-later** — 4 user-facing application crates: `seck-cli` (the binary), `seck-reader` and `seck-reader-priv` (the sandboxed reader processes), `seck-pipeline` (the three-pass analyst/auditor/judge orchestrator).

Why mixed? The building blocks are useful to other security projects — locking them behind AGPL would have prevented adoption. The user-facing application is the surface where SaaS-prevention actually applies: someone hosting seck must share their changes; someone building a different security tool using `seck-crypto` or `seck-sandbox` does not.

Per-crate license is declared in each crate's `Cargo.toml`. `cargo metadata --no-deps --format-version 1 | jq -r '.packages[] | "\(.license) \(.name)"' | sort` enumerates them.

The Lean proof under `proof/` is intended for academic citation under CC-BY-4.0; the proof is a mathematical artifact, not a software artifact in the conventional sense.

### Can I use seck-crypto / seck-sandbox / seck-audit in my own project?

Yes. They're BSD-3-Clause. Add them as path or git dependencies. No copyleft viral effect on your project.

### Can I host seck as a SaaS without sharing my changes?

No. The user-facing application crates (`seck-cli`, `seck-reader`, `seck-reader-priv`, `seck-pipeline`) are AGPL-3.0-or-later. Hosting users get the source of any modifications. Either share your changes or talk to <resistant@tuta.com> about a commercial license.
