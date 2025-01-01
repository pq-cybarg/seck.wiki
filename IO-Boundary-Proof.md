# IO Boundary Proof

`proof/` is a Lean 4 Lake project. The main theorem:

```lean
theorem io_boundary (h : HostProgram) (r : ReaderProgram) :
    (HostProgram.toTrace h).satisfiesIOBoundary
  ∧ (ReaderProgram.toTrace r).satisfiesIOBoundary
```

In plain English: **every program built from the model's host and reader constructors produces an effect trace where**

1. every `openP` path is untainted,
2. every `execP` path / argv / env entry is untainted,
3. no `netConn` step exists,
4. every `writeF` of tainted bytes targets either FD 3 (host stdin pipe) or FD 5 (report pipe).

The theorem has **zero `sorry`** and zero `admit` in the load-bearing files. CI enforces this in two places: `.github/workflows/proof.yml` (running `lake build` + grep), and `seck verify-proof` locally.

## What the proof models

```
proof/Seck/
├── Basic.lean             — Bytes, Fd, hostStdinSinkFd=3, sandboxReportFd=5
├── Effects.lean           — Effect grammar: openP | execP | readF | writeF | netConn
├── Origin.lean            — Origin tag (fromFile | constant | derived); TaggedBytes
├── HostModel.lean         — HostStep (openInput | readInput | spawnChild | pipeBytes | readReport)
├── ReaderModel.lean       — ReaderStep (readInput | execInfer | writeReport)
├── Correspondence.lean    — two audited axioms (see below)
├── IOBoundary.lean        — io_boundary theorem (no sorry)
└── Checker.lean           — decidable Trace.checkIOBoundary for runtime use
```

The host has no constructor that maps to `netConn` and no constructor that emits `writeF` to anything other than FD 3 — those are structurally impossible. The reader is even narrower: only `readInput`, `execInfer` (against a pre-opened binary path), and `writeReport` (to FD 5).

## The two correspondence axioms

```lean
axiom no_tainted_to_untainted_conversion :
  ∀ (h : HostProgram), ∀ s ∈ h.steps,
      (∀ p, s = .openInput p → p.contents.origin.isTainted = false)
    ∧ (∀ fp argv env, s = .spawnChild fp argv env → …)

axiom reader_exec_path_untainted :
  ∀ (r : ReaderProgram), ∀ s ∈ r.steps,
      ∀ p, s = .execInfer p → p.contents.origin.isTainted = false
```

These say: in any Lean-typeable host program, the bytes that flow into paths, argv, or env are untainted. In Rust, this holds by construction — `Tainted<T>` has no public conversion to `OsString`, `PathBuf`, `CString`, `&str`, anything `Command::arg`/`Command::env` or `File::open` accepts. The Lean axiom restates the same invariant at the model level.

We do not extract these axioms mechanically from the Rust source. The correspondence is **audited**, with the audit enforced by three independent runtime mechanisms:

1. **Rust typestate compile-fail cases** (`tests/compile-fail/cases/*.rs`) — 20 cases that confirm `Tainted<T>` cannot reach any escape channel.
2. **Runtime ptrace canary check** — every CI invocation injects a unique canary byte sequence and asserts via `strace` that it never appears in argv, env, paths, or socket destinations.
3. **`seck-trace-check`** — a Rust analog of `Trace.checkIOBoundary`. It parses real `strace -f` output into the same `Effect` grammar as the Lean model and re-runs the decidable check. Driven by cargo-fuzz (5.9M iterations in seconds with no crashes) so even adversarial trace strings cannot crash the parser.

See `proof/CORRESPONDENCE.md` for the full audit notes. This is the same trust posture as seL4 (verified C, but the C compiler is trusted) and CompCert (verified compiler, but its specification is trusted). The limit is honest: there is no production-quality verified Rust compiler today.

## Running the proof locally

```sh
brew install elan-init           # macOS
elan default stable               # installs Lean 4 toolchain (~200MB)
seck verify-proof                 # → "IO-boundary proof builds (no sorry/admit in load-bearing files)"
```

Or directly:

```sh
cd proof && lake build
grep -rn 'sorry\|admit' Seck/IOBoundary.lean Seck/Correspondence.lean   # must print nothing
```

## What the proof does NOT cover

- **LLM semantics.** The boundary is structural — the proof says no byte reaches argv/env/path/socket. It says nothing about whether the LLM follows a prompt-injected instruction. Defenses against that are defense-in-depth (nonce-delimited prompts, three-pass pipeline, canaries) — not formally verified.
- **Unknown vulnerabilities in dependencies.** `llama.cpp`, `landlock`, `seccompiler`, the Linux kernel.
- **Cache-timing / EM side channels.** Out of scope; see `docs/THREAT_MODEL.md`.
- **Approach B in the model.** A is modeled directly. B is covered at the workspace level via `scripts/check-approach-b-invariant.sh` (the no-`seck-taint`-dep CI gate) — the type is unrepresentable in the priv crate in the same way the Lean model's constructors are unrepresentable.
- **The container (Approach C).** We trust podman.

## In the threat model

See [[Threat Model]] for how this layer fits into the overall defense.
