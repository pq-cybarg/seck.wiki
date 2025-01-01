# Sandbox Modes

seck ships three orchestration shapes. Each makes a different tradeoff between TCB size, kernel-feature requirements, and audit-clarity.

```sh
seck analyze ./project --sandbox-mode=a   # default
seck analyze ./project --sandbox-mode=b
# Mode C lives in seck-sandbox::container — invoked by the
# Linux-desktop integration when podman is present.
```

## Approach A — single sandboxed reader

The default. Host opens the file, the reader inherits FD 3 (input) and FD 5 (report). One process, one Landlock/Seatbelt/AppContainer profile.

```
host ──FileSet──▶ seck-reader (FD 3)
                  seck-reader (FD 5) ──report──▶ host
```

**TCB:** `seck-reader` (sees raw bytes, runs the LLM).
**Boundary:** the OS sandbox profile + the Tainted typestate.
**When to use:** every time, unless you specifically need Approach B's structural guarantee.

## Approach B — two-process capability split

`seck-reader` reads the bytes but does no inference; it base64-encodes each frame into a line-delimited `seck_reader_ipc::Message` stream on FD 7. `seck-reader-priv` consumes that structured stream, builds a prompt, and runs the LLM.

```
host ──FileSet──▶ seck-reader (FD 3, --mode=bytes-to-ipc)
                  seck-reader (FD 7) ──IPC msgs──▶ seck-reader-priv (FD 3)
                                                   seck-reader-priv (FD 5) ──report──▶ host
```

The key property: **`seck-reader-priv` has no Cargo dependency on `seck-taint`**. The type `Tainted<T>` is not even in scope in that crate — the compiler cannot accept any code that mentions it. `scripts/check-approach-b-invariant.sh` is the CI gate that proves the dep is absent.

So even if a bug in `seck-reader-priv` did try to splice user bytes into a path or argv, it has no `Tainted<Vec<u8>>` to consume; the type is unrepresentable. The bytes process is incapable of leaking a `Tainted` via argv/env because the type isn't visible in the priv crate.

**TCB:** `seck-reader` (sees bytes) + `seck-reader-priv` (runs inference). Both sandboxed.
**Boundary:** the IPC schema is the only data channel between the two halves.
**When to use:** highest-assurance setting. The Lean proof models A; B adds an *additional* structural argument enforced at the workspace level.

The differential test `crates/seck-cli/tests/diff_modes.rs` runs the same FileSet through A and B and asserts the reports are semantically equivalent — same backend, same temperature, same seed, same findings shape, same profile-hash. Path-level differences are intentional (B reports the SHA3 of the base64 form because it never sees raw bytes).

## Approach C — rootless podman container

`seck-sandbox::container` invokes a rootless podman container with the model and the input file mounted read-only. The container has no network, an empty `/etc`, and a read-only root filesystem. The kernel namespace itself is the boundary.

**TCB:** the podman runtime + the container image (we ship one, signed).
**Boundary:** Linux user-namespace + cgroup + seccomp profile baked into the image.
**When to use:** Linux desktop integration via the DBus portal (Plan 13) when the user prefers OCI isolation; also useful for headless server deployments where rootless podman is already installed.

The container's seccomp profile is bundled into the image and its SHA3-256 is reported in every `sandbox_attestation` block, so reports cross-link with the audit log.

## Choosing a mode

| Property | A | B | C |
|---|---|---|---|
| Single binary | ✓ | | ✓ |
| No external runtime | ✓ | ✓ | (needs podman) |
| Lean 4 model coverage | ✓ | (covered by workspace CI gate) | (delegated to container) |
| Tainted-type unrepresentable in inference process | | ✓ | n/a |
| Sees only structured IPC | | priv-only | n/a |
| Default | ✓ | | |

## Verifying which mode ran

Every report includes `invocation.sandbox_mode` and `sandbox_attestation.sandbox_mode`. The latter is computed inside the sandbox itself, so a mode-A report's attestation reading "A" tells you the OS-level sandbox confirms it.

```json
"invocation": { "sandbox_mode": "B", ... },
"sandbox_attestation": {
  "platform": "linux",
  "sandbox_mode": "B",
  "profile_sha3_256": "e605…",
  "binary_sha3_256": "…"
}
```
