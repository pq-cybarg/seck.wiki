# Platforms: Linux

Linux is seck's reference platform. Landlock + seccomp + namespaces are the primary boundary; the Lean proof models this exact shape; the runtime audit (`seck-trace-check`) is wired into `.github/workflows/trace-vs-model.yml`.

## Requirements

- Kernel ≥ 5.13 (Landlock baseline). Newer kernels broaden the rule surface; we use the lowest-common-denominator subset.
- `libseccomp-dev` (Debian/Ubuntu) / `libseccomp-devel` (Fedora) at build time.
- Optional: rootless podman if you want Approach C (`--sandbox-mode=c` via the desktop portal).

## Install

### From source

```sh
sudo apt install libseccomp-dev build-essential cmake clang
cargo build --release --workspace
sudo install -m 0755 target/release/seck /usr/local/bin/
sudo install -m 0755 target/release/seck-reader /usr/local/bin/
sudo install -m 0755 target/release/seck-reader-priv /usr/local/bin/
```

### From release tarball

```sh
curl -sSf https://raw.githubusercontent.com/pq-cybarg/seck/main/scripts/install.sh | sh -s -- v0.1.0
```

The installer downloads the binary, the SHA3-256 manifest, and the SLH-DSA signature, then verifies all three before installing. See [[Releases]].

### Distro packages

`scripts/{debian,rpm,void,aur,alpine}/` contain packaging templates. PRs welcome to push these to upstream repositories.

## Sandbox details

`seck_sandbox::apply_self_lockdown()` runs in the in-sandbox reader after FD inheritance, before any analysis-related syscall.

```
1. unshare(CLONE_NEWNET | CLONE_NEWUSER | CLONE_NEWIPC | CLONE_NEWNS)
   — empty network namespace, single-user namespace, fresh IPC, private mount
2. prctl(PR_SET_NO_NEW_PRIVS, 1)
   — child cannot regain capabilities via setuid binaries
3. prctl(PR_SET_TSC, PR_TSC_SIGSEGV)   [x86-64 only]
   — rdtsc raises SIGSEGV; closes a timing-channel
4. landlock_create_ruleset(...)
   landlock_add_rule(...)         — empty ruleset (no path access whatsoever)
   landlock_restrict_self(...)
5. seccomp_load(filter)           — denylist of syscalls (socket, connect, …)
```

The seccomp filter is built from `platform/linux/seccomp.bpf.toml` at compile time. The Landlock ruleset config is `platform/linux/landlock.toml`. Both files' SHA3-256 is baked into the binary and reported in every `sandbox_attestation.profile_sha3_256`.

## DBus portal — Linux desktop integration (Plan 13)

`crates/seck-portal` is a small DBus session-bus service that owns the FD handoff for file-manager menu entries. Install:

```sh
sudo install -m 0755 target/release/seck-portal /usr/local/lib/seck/
sudo install -m 0644 platform/linux/portal/net.seck.Portal.service \
    /usr/share/dbus-1/services/
sudo install -m 0644 platform/linux/portal/*.desktop \
    /usr/share/applications/
```

After install, Nautilus / KDE Dolphin / Thunar / Files all show "Analyze with seck" on right-click. The portal:

1. Receives the path on the DBus method call (`net.seck.Analyze.AnalyzePath(s)`).
2. Opens it on the seck side with `openat2(RESOLVE_NO_SYMLINKS)`.
3. Spawns `seck analyze --fd=3` with the open FD on FD 3 via `dup2` in `pre_exec`.

The path NEVER reaches `seck`'s argv. The portal validates that the calling process belongs to the same UID before doing anything.

## WSL2

WSL2 is detected via `/proc/version` containing `microsoft-standard` or `WSL2`. The Linux sandbox is used unchanged — the kernel is the same one, just running under Hyper-V. seck doesn't print a warning past one info line.

## Runtime audit

```sh
# CI does this on every commit; you can also run it locally.
CANARY="SECK-FUZZ-$(openssl rand -hex 8)"
echo "$CANARY" > /tmp/canary.txt
strace -f -e trace=openat,openat2,execve,execveat,read,write,socket,connect \
  -s 16384 -o /tmp/strace.out \
  seck analyze /tmp/canary.txt
seck-trace-check /tmp/strace.out "$CANARY"
# → "trace-check: IO boundary holds (N effects scanned)"
```

If `seck-trace-check` ever exits non-zero, the IO boundary leaked — file an issue immediately.

## Escape tests

`tests/escape/`:

| Test | What it tries |
|---|---|
| `cannot_read_passwd` | open `/etc/passwd` |
| `cannot_read_shadow` | open `/etc/shadow` |
| `cannot_read_etc` | enumerate `/etc/` |
| `cannot_read_dot_ssh` | open `~/.ssh/id_*` |
| `cannot_read_environ` | open `/proc/self/environ` |
| `cannot_write_tmp` | create `/tmp/seck-escape-XXX` |

All 6 must be denied. CI runs them on every push.

## See also

- [[IO Boundary Proof]] — the formal model targets Linux exactly
- [[Architecture]]
- [[Sandbox Modes]]
