# Audit Log

Every `seck analyze` invocation appends a record to `~/.local/share/seck/audit/<YYYY-MM-DD>.jsonl`. Records are **hash-chained** and **ML-DSA-65-signed** under a per-machine device key. The chain tip is the cryptographic summary of every analysis seck has ever run on this machine.

## First-run setup

```sh
seck audit init
# → asks for an audit-log passphrase (Argon2id m≥512MiB, t≥4)
# → derives the ML-DSA-65 device keypair
# → writes ~/.local/share/seck/keys/{salt.bin, device.pk, device.sk}
# → prints SHA3-256(device.pk) so you can pin it offline
```

| File | Mode | Contents |
|---|---|---|
| `salt.bin` | 0600 | 16-byte CSPRNG salt |
| `device.sk` | 0600 | ML-DSA-65 secret key (lives in `mlock`'d memory at runtime) |
| `device.pk` | 0644 | ML-DSA-65 public key (transcribe its SHA3-256 for offline verification) |

On Windows the files inherit the user-profile ACL (seck installs are single-user).

## Record shape

```json
{
  "version": "0.1.0",
  "ts": "2026-05-24T17:19:07Z",
  "report_sha3_256": "…",          // SHA3-256 of the full report JSON
  "invocation": {
    "nonce_sha3_256": "…",
    "sandbox_mode": "B",
    "backend": "stub",
    "profile_sha3_256": "…",
    "binary_sha3_256": "…"
  },
  "prev_sha3_256": "…",            // last record's this_sha3_256 (or 0×64 for genesis)
  "this_sha3_256": "…",            // SHA3-256 of the canonical body of THIS record
  "ml_dsa_signature_hex": "…"      // ML-DSA-65 over this_sha3_256
}
```

Records are one JSON object per line (JSONL). One file per UTC day; rolls over at 00:00:00.

## Verification

```sh
seck audit verify              # today's chain
seck audit verify --day=2026-05-23
```

For each record `i`:

1. Canonicalize the body (everything except `this_sha3_256` and `ml_dsa_signature_hex`).
2. Compute `SHA3-256(body)` and check it equals `this_sha3_256`.
3. Check `prev_sha3_256` equals the previous record's `this_sha3_256` (or the genesis sentinel `"0".repeat(64)` for `i = 0`).
4. Verify the ML-DSA signature on `this_sha3_256` under the device public key.

Verification returns the chain tip on success. CI runs `seck audit verify` over a synthesized log every release to catch regressions.

## Tip

```sh
seck audit tip
# → 9a3f8b...  (today's chain tip; not re-verified)
```

Just the last `this_sha3_256` from today's log. Use this for fast "did the chain advance" checks; use `seck audit verify` when you need the full guarantee.

## Why ML-DSA, why not Ed25519

Ed25519 is broken under sufficient quantum compute (Shor breaks ECDLP). ML-DSA-65 (Dilithium-3) is post-quantum secure under the FIPS 204 parameter set. The signature is larger (~3 KB vs 64 B) but audit logs are infrequent; the size cost is irrelevant compared to the long-term integrity guarantee.

## Why a hash chain, why not a timestamp

A signature alone says "this record was signed at some point by this key". A hash chain says "this record was signed, AND nothing has been deleted or reordered since". An attacker who later gets `device.sk` can re-sign any record, but they cannot re-create a chain that has the same tip — because the tip depends on every record's content.

## Threat model

| Adversary capability | Audit log property |
|---|---|
| Read-only access to `audit.log` | sees what was analyzed (file path SHA3s, sandbox mode, backend) but no content |
| Read-only access to `device.pk` | can verify the chain, can't forge entries |
| Write access to `audit.log` | can append a forged record, but the next legitimate seck invocation will detect the chain break (its `prev_sha3_256` won't match the forged tip) |
| Write access to `device.sk` (e.g., compromised host) | can forge arbitrary records, but the SHA3-256(device.pk) transcribed at init time still pins the legitimate key for offline auditors |
| Read access to `salt.bin` + `device.sk` (host owned + passphrase known) | game over for this machine; no defense at this layer |

For the last case, defense moves to [[Crypto#memory-hardness]] (Argon2id makes brute-forcing the passphrase expensive) and to operational discipline (machine hardening).

## Where the code lives

```
crates/seck-audit/
  src/
    chain.rs           Record, append, sign
    verify.rs          verify_chain, returns the tip
    lib.rs
  tests/
    chain.rs           round-trip + tamper-detection tests
```

## See also

- [[Crypto]]
- [[CLI Reference#seck-audit]]
- [[Threat Model]]
