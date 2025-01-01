# Contributing

## Before you start

- Read [[Architecture]] and [[Threat Model]] — they're short and they explain the constraints every change has to respect.
- Look at `docs/superpowers/specs/2026-05-19-seck-sandboxed-llm-analyzer-design.md` for the original design.
- Look at `docs/superpowers/plans/2026-05-20-seck-*` for per-feature implementation plans.

## Build + test

```sh
git clone https://github.com/pq-cybarg/seck.git
cd seck

cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo build --workspace                  # debug bins (needed for diff_modes integration test)
cargo test --workspace
seck verify-proof                         # Lean: needs `lake` on PATH

# Also:
( cd tests/compile-fail && cargo test )   # 20 typestate compile-fail cases
( cd tests/pair && cargo test )           # 9 pairing integration tests
( cd tests/escape && cargo test )         # 6 Linux sandbox-escape regressions (Linux only)
```

The Rust toolchain is pinned to `1.95.0` via `rust-toolchain.toml`. Bumping it requires regenerating the trybuild `.stderr` snapshots (`TRYBUILD=overwrite cd tests/compile-fail && cargo test`) and bumping the pin file in the same commit.

## CI gates (all must be green)

| Workflow | What |
|---|---|
| `ci` | fmt + clippy -D warnings + workspace build + workspace test + trybuild compile-fail |
| `macos` | same as ci on macOS-14, plus Seatbelt-profile parse + macOS escape suite |
| `windows` | cargo check + release build + workspace test + escape suite + msbuild shellext |
| `proof` | `lake build`, no `sorry`/`admit` in load-bearing files |
| `trace-vs-model` | full strace audit on `--sandbox-mode=a` and `=b` |
| `crypto-audit` | `scripts/audit-no-sha2.sh` (forbid SHA-2 in source) |
| `repro` | same-runner determinism check (build twice, diff SHA3) |

## Style

- `cargo fmt` is enforced (`cargo fmt --all -- --check` in CI).
- `-D warnings` for clippy is enforced. The workspace lint table allows `clippy::doc_lazy_continuation` because we have legitimate "Landlock + seccomp + …" prose; everything else is denied.
- Comments: `//!` for module docs, `///` for item docs, plain `//` for line comments. Do NOT use `/* … */` block comments.
- Per CLAUDE.md guidance the repo follows: prefer terse code; avoid feature-creep; don't add error-handling for things that can't happen; default to no comments unless the WHY is non-obvious.
- Public APIs go in a `pub fn` (snake_case), `pub struct` (PascalCase), `pub mod` (snake_case). No `pub use` re-exports unless the consuming crate genuinely benefits.

## Adding a sandbox backend

1. Implement the `seck_plugin::SandboxBackend` trait.
2. Add a module under `crates/seck-sandbox/src/<platform>.rs`, `cfg(target_os = "<platform>")`.
3. Wire into `seck-sandbox/src/lib.rs::{default_backend, apply_self_lockdown, bundled_profile_hash}`.
4. Add escape regressions under `tests/escape-<platform>/`.
5. Update [[Threat Model]] and [[Sandbox Modes]].

## Adding an LLM backend

1. Implement `seck_plugin::LlmBackend` (`name`, `load`, `generate`).
2. Module under `crates/seck-infer/src/<name>.rs` behind a Cargo feature flag.
3. Make `generate` honor `temperature=0` and the provided seed — the pipeline verifies determinism by running twice and diffing.
4. Update [[Backends]] and (if there's a default-config story) [[Models]].

## Touching the Lean proof

Any change to `Tainted<T>`'s public API, or to the `seck-fd` sole-sink discipline, may invalidate the audited Lean axioms in `proof/Seck/Correspondence.lean`. Verify by:

```sh
seck verify-proof
```

If the theorem still holds, no proof changes are needed (the axioms are the model-level restatement of the typestate, not a syntactic check). If the typestate changes shape, update `proof/Seck/HostModel.lean` / `proof/Seck/ReaderModel.lean` accordingly and prove `io_boundary` again with no `sorry`. CI will not let `sorry` land in the load-bearing files.

See [[IO Boundary Proof]].

## Commit messages

Prefix shapes used in the repo:

- `feat(<area>):` — new functionality
- `fix(<area>):` — bug fix
- `refactor(<area>):` — no behavior change
- `docs:` — documentation only
- `chore:` — tooling, CI, dependency bumps
- `test:` — tests only

The CI fix saga used `fix(ci): round N — <summary>` so the rounds are easy to bisect. The same pattern fits any debugging arc.

## Security disclosures

Email <resistant@tuta.com> with subject `seck security: …`. Don't open a GitHub issue for a vulnerability.

## License

Mixed:

- **BSD-3-Clause** is the workspace default — applies to 25 library crates (typestate, sandbox, crypto, audit, pair, etc.).
- **AGPL-3.0-or-later** overrides for the 4 user-facing application crates (`seck-cli`, `seck-reader`, `seck-reader-priv`, `seck-pipeline`).

By contributing you agree your changes are released under the license of the crate you're modifying. PRs that touch a permissive crate stay permissive; PRs that touch an AGPL crate stay AGPL. If a PR introduces a new crate, default it to BSD-3-Clause unless it's clearly part of the user-facing pipeline.

See `LICENSE-BSD-3-CLAUSE` and `LICENSE-AGPL` at the repo root, and the per-crate `Cargo.toml` `license = ...` field for the authoritative answer.
