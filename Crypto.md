# Crypto

Every primitive in seck is either post-quantum or memory-hard. SHA-2 is forbidden in source and `scripts/audit-no-sha2.sh` is a CI gate. The `--fips` flag locks runtime crypto to FIPS-203/204/205 parameter sets.

## Inventory

| Use | Algorithm | Spec | Where |
|---|---|---|---|
| Hashing — file SHA, audit chain links, nonce commitments | **SHA3-256** (Keccak) | FIPS 202 | `seck-crypto::hash` |
| Release signatures (offline keys) | **SLH-DSA-SHAKE-128s** (stateless hash-based) | FIPS 205 | `seck-crypto::sign::slh_dsa_*` |
| Audit-log record signatures (online) | **ML-DSA-65** (Dilithium-3) | FIPS 204 | `seck-crypto::sign::ml_dsa_*` |
| KEM (reserved slot, no network on analysis path) | **ML-KEM-768** (Kyber-768) | FIPS 203 | `seck-crypto::kem` |
| Memory-hard passphrase KDF | **Argon2id** (m ≥ 512 MiB, t ≥ 4, p ≥ 4) | RFC 9106 | `seck-crypto::kdf` |
| Symmetric AEAD | **AES-256-GCM-SIV** or **XChaCha20-Poly1305** | RFC 8452 / RFC 8439 | `seck-crypto::sym` |
| Mobile pairing X25519 + PSK | **X25519** + 32-byte PSK | RFC 7748 | `seck-pair` |

## NIST KATs

`seck-crypto`'s test suite runs the NIST Known Answer Tests for SHA3-256, SLH-DSA-SHAKE-128s, ML-DSA-65, ML-KEM-768. Any drift in dependency versions that broke a KAT would surface immediately in `cargo test`.

## --fips runtime gate

```sh
seck analyze ./file --fips
```

Calls `seck_crypto::fips::enable_fips()`. Any subsequent call to a non-FIPS primitive returns `FipsViolation`. The flag is a forward-looking guard — every currently-exposed primitive is already FIPS-aligned, so it's a no-op for now; the test surface ensures that stays true.

## Hashing only with SHA3

`scripts/audit-no-sha2.sh`:

```sh
#!/usr/bin/env bash
set -euo pipefail
if grep -rIn -E 'sha2|sha-2|sha256\b|sha-256|sha512' \
     --include='*.rs' --include='*.toml' \
     crates/; then
  echo "FAIL: SHA-2 references in source"
  exit 1
fi
```

This is a CI gate. SHA-2 is forbidden because it has a structural collision-resistance gap vs SHA3 against quantum collision attacks (Grover gives a 2^128 → 2^85.3 collision bound on SHA-2, which is below the FIPS-203/204/205 security level).

## Memory hardness

`seck-mem-hard::LockedBytes` wraps `mlock(2)` + `zeroize` for any sensitive key material:

```rust
let key: LockedBytes = device_key::derive_device_key(passphrase, &salt);
// `key` is mlocked (never swapped to disk) and zeroized on drop.
```

The audit-log signing key (an ML-DSA-65 secret) lives in a `LockedBytes` from the moment Argon2id derives it until it's used to sign a record. Argon2id parameters are tuned to require 512 MiB+ of RAM, making rainbow-table / hardware-acceleration attacks expensive.

## Per-machine device key

`seck audit init` generates a per-machine ML-DSA-65 keypair from a passphrase:

1. Random 16-byte salt (CSPRNG, written to `~/.local/share/seck/keys/salt.bin` mode 0600).
2. Argon2id(passphrase, salt) → 32-byte seed.
3. ML-DSA.KeyGen(seed) → (pk, sk).
4. `sk` lives in `LockedBytes`; `pk` is written to `device.pk` mode 0644.

`device.pk`'s SHA3-256 is printed at init time so you can transcribe it for offline verification.

## See also

- [[Audit Log]] — how ML-DSA signatures chain together
- [[Releases]] — how SLH-DSA signs the published tarballs
- [[Threat Model]] — the broader posture
