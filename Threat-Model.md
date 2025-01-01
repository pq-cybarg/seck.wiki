# Threat Model

## Adversary

Supplies arbitrary file content (binary, malformed, adversarial Unicode, embedded prompt-injection payloads, large/recursive structures).

## What seck claims

1. **No input bytes appear in argv, env, paths, URLs, DNS, or shell strings** of the host process. Enforced by the Rust typestate (20 trybuild compile-fail cases in `tests/compile-fail/`) and a runtime ptrace canary check.
2. **The in-sandbox process cannot escape the sandbox.** Linux: Landlock + seccomp + namespaces (`tests/escape/` — 6 escapes all denied). macOS: Seatbelt SBPL (`tests/escape-macos/` — 6 escapes all denied). Windows: AppContainer + Job + mitigation cascade (`tests/escape-windows/`).
3. **No network egress occurs during analysis.** Empty network namespace; seccomp denies `socket()`. `--airgap` is the default; reports include the sandbox profile hash.
4. **LLM output cannot inject terminal control sequences.** Sanitizer in `seck-report::sanitize` strips ANSI / OSC 8 / BiDi / ZWJ before any rendering.
5. **Same input → same output bytes.** Deterministic at `temperature=0` + fixed seed. Reports include SHA3-256 of inputs, model, sandbox profile, and per-pass seed.
6. **Reproducible releases.** SLH-DSA-SHAKE-128s signatures + bit-identical same-runner builds (see `.github/workflows/repro.yml`).

## Layer 1 — Rust typestate

`Tainted<T: Zeroize>` has no public conversion to `OsString`, `PathBuf`, `CString`, `&str`, anything `Command::arg`/`Command::env` or `File::open` accepts. Twenty `trybuild` compile-fail cases exercise the discipline. The crate is `#![deny(unsafe_code)]`; the only `unsafe` is quarantined in `seck-host-unsafe`.

## Layer 2 — OS-level sandbox

Applied by `seck_sandbox::apply_self_lockdown()` in the reader's main(), before any FD inheritance.

| Platform | Mechanism | File / Module |
|---|---|---|
| Linux | Landlock empty ruleset + seccomp denylist + namespaces + `PR_SET_NO_NEW_PRIVS` + `PR_SET_TSC=PR_TSC_SIGSEGV` | `crates/seck-sandbox/src/linux.rs`, `platform/linux/{seccomp.bpf.toml,landlock.toml}` |
| macOS | Seatbelt SBPL (`sandbox_init_with_parameters` over `system.sb`) | `crates/seck-sandbox/src/macos.rs`, `platform/macos/seatbelt.sb` |
| Windows | AppContainer SID + restricted token + Job Object (KILL_ON_JOB_CLOSE + DIE_ON_UNHANDLED_EXCEPTION) + mitigation cascade (ACG / CIG / DEP / ASLR / EAF / strict-handle / image-load policy / extension-point-disable / syscall-disable) | `crates/seck-sandbox/src/windows.rs` |
| Container | Rootless podman, read-only rootfs, empty /etc, no network, seccomp profile | `crates/seck-sandbox/src/container.rs` |

Profile contents are SHA3-256'd into every report. The `sandbox_attestation.profile_sha3_256` is computed inside the sandbox, so a tampered profile would be visible.

## Layer 3 — Lean 4 machine-checked proof

`proof/` proves `Trace.satisfiesIOBoundary` for any program built from the model's host/reader constructors. No `sorry` / `admit` in the load-bearing files; CI enforces this.

The proof rests on two audited correspondence axioms (see [[IO Boundary Proof]]). Those are independently enforced at runtime by:

- Plan-01's 20 typestate compile-fail tests,
- Plan-01's ptrace canary check (per-CI canary asserted not in argv/env/paths/sockets via strace),
- Plan-05's `seck-trace-check` (Rust analog of `Trace.checkIOBoundary`, cargo-fuzz-driven on the strace parser).

A real exploit would have to evade all three.

## What seck does NOT claim

- **Defense against unknown vulnerabilities in dependencies.** `llama.cpp`, `landlock`, `seccompiler`, the Linux kernel, podman, the macOS Seatbelt implementation, Windows AppContainer.
- **Defense against cache-timing / EM side channels.** Out of scope.
- **Immunity to prompt injection.** Mitigations (nonce-delimited prompts, three-pass pipeline, canaries) are defense-in-depth. The formal guarantee covers the IO boundary, not LLM semantics.
- **Verified Rust compiler.** No such thing exists at production quality today. The trust posture is the same as seL4 (verified C, trusted C compiler) and CompCert (verified compiler, trusted specification).
- **Cross-distro bit-identical releases.** Same-runner is proven (`.github/workflows/repro.yml`). Cross-distro requires a hermetic toolchain (Nix / Docker / static musl); tracked as Plan-15 follow-up.

## Crypto posture

See [[Crypto]] for the full inventory. All primitives are post-quantum or memory-hard; SHA-2 is forbidden in source.

| Use | Algorithm |
|---|---|
| Hashing | SHA3-256 |
| Release signatures | SLH-DSA-SHAKE-128s (FIPS 205) |
| Audit-log signatures | ML-DSA-65 (FIPS 204) |
| Reserved KEM | ML-KEM-768 (FIPS 203) |
| KDF | Argon2id (m≥512MiB, t≥4, p≥4) |
| AEAD | AES-256-GCM-SIV / XChaCha20-Poly1305 |

## Reporting a vulnerability

Email <resistant@tuta.com> with subject `seck security: …`.
