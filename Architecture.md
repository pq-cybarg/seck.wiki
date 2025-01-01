# Architecture

seck is a host process that walks paths, opens files safely, and pipes their contents to a sandboxed reader process that runs an LLM. The whole design is organized around one invariant: **no untrusted byte ever reaches `argv` / `env` / a path / a URL / DNS / a `socket()` destination**.

```
┌───────────────────────────────────────────────────────────────────────────┐
│ host process (seck)                                                        │
│   • walks path with openat2(RESOLVE_NO_SYMLINKS | NO_MAGICLINKS | NO_XDEV)│
│   • each byte read in is wrapped in `Tainted<T: Zeroize>`                 │
│   • only API that emits a Tainted: `write_to_sandbox_pipe`                │
│                                                                            │
│   spawn child ─► pre_exec: apply_self_lockdown()                          │
│                  pre_exec: dup2(stdin_pipe, 3); dup2(report_pipe, 5)      │
└────────────────────────────────────────────────┬──────────────────────────┘
                                                 │ FD 3 (in)
                                                 │ FD 5 (out)
                                                 ▼
                            ┌────────────────────────────────────────────┐
                            │ in-sandbox reader                          │
                            │   • Landlock / Seatbelt / AppContainer    │
                            │   • reads FD 3 (per-frame protocol)        │
                            │   • assembles nonce-delimited prompt       │
                            │   • runs the LLM (stub / llama.cpp /       │
                            │     Ollama / MLX)                          │
                            │   • writes JSON report to FD 5             │
                            └────────────────────────────────────────────┘
```

## The three layers

| Layer | Property | Mechanism |
|---|---|---|
| 1 | **You cannot write code that lets a tainted byte escape** | Rust typestate `Tainted<T>`. No public conversion to `OsString`, `PathBuf`, `CString`, `&str`, anything `Command::arg`/`env` or `File::open` accepts. 20 trybuild compile-fail cases assert the discipline. |
| 2 | **Even if the code is wrong, the kernel won't let the process do it anyway** | Landlock + seccomp + namespaces (Linux); Seatbelt SBPL (macOS); AppContainer + Job Object + mitigation cascade (Windows). Per-platform `apply_self_lockdown()` runs before any FD inheritance. |
| 3 | **A Lean 4 proof and a runtime audit verify both layers actually hold** | `proof/` contains a machine-checked proof of `io_boundary` with zero `sorry`. `seck-trace-check` parses real `strace` output and re-runs the decidable checker against every CI invocation. |

A real exploit would need to evade all three at once. See [[IO Boundary Proof]] and [[Threat Model]].

## Sandbox modes

Three orchestration shapes — same Lean theorem applies to A and B; C delegates the boundary to the container runtime. See [[Sandbox Modes]] for the full breakdown.

- **A** — single sandboxed reader (default)
- **B** — two-process capability split: `seck-reader` (sees bytes) and `seck-reader-priv` (runs inference, has no `seck-taint` dep — `Tainted<T>` is unrepresentable there)
- **C** — rootless podman container (the kernel namespace itself is the boundary)

## The Tainted typestate

`crates/seck-taint`:

```rust
pub struct Tainted<T: Zeroize> { value: T, _no_send: PhantomData<*const ()> }

impl<T: Zeroize> Drop for Tainted<T> {
    fn drop(&mut self) { self.value.zeroize(); }
}

// No Display, Debug, Deref, AsRef, From, Into, ToString.
// The *only* eliminator:
pub fn write_to_sandbox_pipe<Tag>(
    bytes: Tainted<Vec<u8>>,
    fd: &SandboxFd<Tag>,
) -> Result<(), FdError> { /* … */ }
```

A `Tainted<Vec<u8>>` has nowhere to go except into a `SandboxFd<Stdin>` (the pre-opened pipe whose other end is the sandboxed reader). The compiler enforces this; the trybuild cases keep proving it; the Lean theorem matches the same shape.

## FD / HANDLE handoff (no argv path)

For GUI integration (drag-and-drop applet, file-manager portal, Windows IExplorerCommand), the host opens the target itself and hands the open FD (Unix) or HANDLE (Windows) to seck:

```sh
exec 7</path/to/target.rs
seck analyze --fd=7        # Unix
seck analyze --handle=12345 # Windows (HANDLE via STARTUPINFOEXW + PROC_THREAD_ATTRIBUTE_HANDLE_LIST)
```

The path itself never appears in `seck`'s argv. See [[Platforms Linux]] · [[Platforms macOS]] · [[Platforms Windows]].

## Where things live

```
crates/
  seck-taint              Tainted<T>
  seck-fd                 SandboxFd<Tag>, sole-sink write_to_sandbox_pipe
  seck-host-unsafe        openat2/O_NOFOLLOW resolvers (quarantined unsafe)
  seck-host               walker, fileset, orchestrator(s)
  seck-sandbox            Landlock / Seatbelt / AppContainer backends
  seck-reader             in-sandbox process; analyze OR --mode=bytes-to-ipc
  seck-reader-priv        Approach-B inference orchestrator (no seck-taint dep)
  seck-reader-ipc         line-delimited JSON IPC between bytes/priv
  seck-infer              stub / llama.cpp / Ollama / MLX backends
  seck-pipeline           three-pass analyst/auditor/judge (det@temp=0+seed)
  seck-crypto             SHA3 / SLH-DSA / ML-DSA / ML-KEM / Argon2id / AES-GCM-SIV
  seck-audit              hash-chained ML-DSA-signed audit log
  seck-host-net           quarantined TLS downloader (allow-listed hosts)
  seck-trace-check        Rust analog of the Lean decidable checker
  seck-mcp                MCP JSON-RPC 2.0 server
  seck-web                axum localhost-only HTML reports
  seck-tui                ratatui no-mouse viewer
  seck-cli                `seck` binary
  …

proof/                    Lean 4 Lake project (no sorry in load-bearing files)
platform/{linux,macos,windows,ios,android}/
tests/{compile-fail,escape,escape-macos,escape-windows,pipeline,pair}/
```
