# Platforms: macOS

macOS uses Seatbelt SBPL (the kernel-level sandbox via `sandbox_init_with_parameters`). Different mechanism from Linux's Landlock+seccomp, same Lean theorem applies.

## Requirements

- macOS 12+ (Seatbelt is in every release; we test on 14 and 26 Tahoe).
- Apple Silicon or Intel; aarch64 is the primary CI target.
- Rust toolchain (`rustup default stable`); no special build deps.

## Install

### From source

```sh
brew install cmake
cargo build --release --workspace
sudo install -m 0755 target/release/seck /usr/local/bin/
sudo install -m 0755 target/release/seck-reader /usr/local/bin/
sudo install -m 0755 target/release/seck-reader-priv /usr/local/bin/
```

### From release tarball

```sh
curl -sSf https://raw.githubusercontent.com/pq-cybarg/seck/main/scripts/install.sh | sh -s -- v0.1.0
```

The installer downloads + verifies SLH-DSA + SHA3-256 before installing. See [[Releases]].

### Homebrew (planned)

`scripts/brew/seck.rb` is a template. Once a release is published, push it to homebrew-core.

## Sandbox details

`seck_sandbox::apply_self_lockdown()` reads `platform/macos/seatbelt.sb` (which is a Scheme-like SBPL profile) and applies it via `sandbox_init_with_parameters`. The profile starts from `(deny default)` and explicitly allows only:

```scheme
(import "system.sb")  ; system services (Mach lookups, …)
(allow file-read* (subpath (param "MODEL_DIR")))
(allow file-read*
       (literal "/dev/null")
       (literal "/dev/random")
       (literal "/dev/urandom")
       (subpath "/usr/share")
       (subpath "/usr/lib")
       (subpath "/System/Library"))
(allow process-exec (literal (param "INFER_BIN")))
;; explicit deny network*, mach-issue-extension, posix-spawn for anything else
```

Parameters are filled in at runtime via `SECK_MODEL_DIR` and `SECK_INFER_BIN`. Defaults are `/tmp` and `/usr/bin/true` respectively — change them to your model directory and llama-runner path for real analysis.

The profile's SHA3-256 is computed at compile time (`include_bytes!`) and embedded; every `sandbox_attestation.profile_sha3_256` reports it.

## Seck.app applet (Plan 02)

`platform/macos/applet/` is a Swift Package that builds a drag-and-drop `Seck.app`. Drag a file onto its icon; it:

1. Opens the file with `open(O_NOFOLLOW | O_CLOEXEC)`.
2. Fork+execs `seck analyze --fd=3` with the FD on FD 3 via `posix_spawn_file_actions_t`.
3. Streams the report into a NSWindow showing the rendered output (sanitized via `seck-report::renderer::render_html` first).

The path never reaches `seck`'s argv.

Build:

```sh
cd platform/macos/applet
swift build -c release
cp -r .build/release/Seck.app /Applications/
```

## Finder Quick Action (Plan 02 follow-up)

`platform/macos/quick-action/` ships a `.workflow` you can drag into `~/Library/Services`. Right-click a file in Finder → Services → "Analyze with seck". Internally calls the same FD-handoff path the applet uses.

## Escape tests

`tests/escape-macos/`:

| Test | What it tries |
|---|---|
| `cannot_read_user_home_root` | open `~/` |
| `cannot_open_etc_passwd` | open `/etc/passwd` |
| `cannot_tcp_connect` | `connect(2)` to localhost:80 |
| `cannot_write_tmp` | create `/tmp/seck-escape-XXX` |
| `cannot_exec_sh` | spawn `/bin/sh` |
| `cannot_open_keychain` | open the user's keychain DB |

All 6 must be denied. Tested on macOS 14 + 26 Tahoe.

## Known gotchas

- **The applet bundle's `.build/` directory was historically committed by accident.** It's now in `.gitignore`. If you cloned an older revision, `git clean -fxd platform/macos/applet/.build` to drop it.
- **`SECK_INFER_BIN` defaults to `/bin/true`.** If you forget to set it for a real backend, the sandbox load succeeds and analysis fails with "cannot exec /bin/true" — set it to your llama runner.
- **socket() succeeds even under `(deny network*)`.** Seatbelt denies `connect`/`bind`, not `socket`. We don't test for `socket()` denial; we test for `connect()` denial.

## See also

- [[Platforms Linux]]
- [[Sandbox Modes]]
- [[Architecture#fd-handle-handoff]]
