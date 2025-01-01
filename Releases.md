# Releases

Plan 15 ships reproducible, PQ-signed releases. The verification chain is:

```
release tarball  ──(SHA3-256)──▶  manifest
manifest         ──(SLH-DSA-SHAKE-128s)──▶  signature
release.pubkey  ←── pinned via SHA3-256 transcribed at first-install
```

## Cryptographic primitives

- **SLH-DSA-SHAKE-128s** (FIPS 205) for the signature. Stateless hash-based signature; post-quantum secure; offline key.
- **SHA3-256** for content integrity.
- The same offline key signs the model manifests (see [[Models]]).

## What gets signed

Per release:

- `seck-x86_64-unknown-linux-gnu` (binary tarball)
- `seck-aarch64-unknown-linux-gnu`
- `seck-aarch64-apple-darwin`
- `seck-x86_64-apple-darwin`
- `seck-x86_64-pc-windows-msvc.zip`
- (and the corresponding `.sha3` + `.slhdsa` files)

A single manifest JSON enumerates artifact-name → SHA3-256. The manifest is signed with the offline SLH-DSA key. Downloaders verify the SHA3 first, then the SLH-DSA signature on the manifest.

## Tooling

```sh
# Signing (release maintainer, offline machine)
seck-release-sign --sk RELEASE_KEY.sk \
    --binary target/release/seck-aarch64-apple-darwin \
    --out seck-aarch64-apple-darwin.slhdsa
```

```sh
# Verification (end user)
seck-verify-release --pubkey RELEASE_KEY.pub \
    --binary seck-aarch64-apple-darwin \
    --sig seck-aarch64-apple-darwin.slhdsa
```

`crates/seck-release-sign` and `crates/seck-verify-release` are tiny standalone binaries (no other workspace deps beyond `seck-crypto`). They build on every platform; verification works on Linux, macOS, Windows, BSD, illumos.

## Reproducibility

`.github/workflows/repro.yml` builds the workspace twice on the same Ubuntu LTS runner (with `cargo clean` between) and asserts a SHA3-256 over the concatenated, name-sorted binaries matches.

Per-artifact knobs live in `[profile.release]` in Cargo.toml:

```toml
[profile.release]
codegen-units = 1     # determinism
debug = 0             # no debug-info noise
strip = "symbols"     # strip the FINAL binary only
opt-level = 3
lto = false           # LTO has non-determinism risk; off by default
```

RUSTFLAGS at CI time is **link-time only** (`-C link-arg=-Wl,-z,relro,-z,now`). The cautionary tale: setting strip via RUSTFLAGS instead of Cargo profile corrupts library rlibs (cargo applies RUSTFLAGS to every compilation unit, including deps), which causes downstream link failures and E0463 inside reqwest. Lesson: knobs that affect output go in `[profile.release]`; knobs that affect linking go in RUSTFLAGS.

### Cross-distro is a follow-up

`ubuntu-24.04` and `ubuntu-22.04` ship different glibc + linker versions. Cross-distro bit-identity needs a hermetic toolchain (Nix / Docker / static musl). Same-runner is the verifiable claim today; the hermetic extension is tracked as a Plan-15 follow-up.

## Installer

`scripts/install.sh`:

```sh
#!/usr/bin/env bash
set -euo pipefail
OS="$(uname -s)"; ARCH="$(uname -m)"
case "$OS-$ARCH" in
  Linux-x86_64)  ASSET="seck-x86_64-unknown-linux-gnu" ;;
  Linux-aarch64) ASSET="seck-aarch64-unknown-linux-gnu" ;;
  Darwin-arm64)  ASSET="seck-aarch64-apple-darwin" ;;
  Darwin-x86_64) ASSET="seck-x86_64-apple-darwin" ;;
  *) echo "unsupported platform"; exit 1 ;;
esac
VERSION="${1:-latest}"
BASE="${SECK_DOWNLOAD_BASE:-https://github.com/pq-cybarg/seck/releases/${VERSION}/download}"

TMP="$(mktemp -d)"
trap 'rm -rf "$TMP"' EXIT
curl -fsSL -o "$TMP/seck"        "$BASE/$ASSET"
curl -fsSL -o "$TMP/seck.sha3"   "$BASE/$ASSET.sha3"
curl -fsSL -o "$TMP/seck.slhdsa" "$BASE/$ASSET.slhdsa"

# 1. SHA3-256
EXPECTED="$(awk '{print $1}' "$TMP/seck.sha3")"
COMPUTED="$(openssl dgst -sha3-256 "$TMP/seck" | awk '{print $2}')"
[[ "$EXPECTED" == "$COMPUTED" ]] || { echo "FAIL: sha3"; exit 1; }

# 2. SLH-DSA
seck-verify-release --pubkey "${SECK_RELEASE_PUBKEY_PATH}" \
    --binary "$TMP/seck" --sig "$TMP/seck.slhdsa"

# 3. SLSA (optional, if slsa-verifier is installed)
if command -v slsa-verifier >/dev/null 2>&1; then
  slsa-verifier verify-artifact "$TMP/seck" \
    --provenance-path "$BASE/multiple.intoto.jsonl" \
    --source-uri github.com/pq-cybarg/seck
fi

install -m 0755 "$TMP/seck" /usr/local/bin/seck
```

The first install needs the project's published SLH-DSA public key (`RELEASE_KEY.pub`). Its SHA3-256 is documented in `docs/RELEASE_KEY.md`.

## Packaging

`scripts/`:

- `debian/control` — Debian package metadata
- `rpm/seck.spec` — RPM spec
- `void/template` — Void Linux template
- `aur/PKGBUILD` — Arch User Repository
- `alpine/APKBUILD` — Alpine package
- `brew/seck.rb` — Homebrew formula (planned)
- `install.sh` — universal installer

All sourced from the same release tarball.

## See also

- [[Crypto]] — SLH-DSA details
- [[Reproducing Reports]] — same-input-same-output for analyses (not releases)
