# Reproducing Reports

A core seck property: **same model + same input + same per-run nonce ⇒ same output bytes, byte-for-byte**. This is what makes the audit log meaningful — the chain anchors a verifiable hash of the bytes that the LLM saw and emitted.

## What's controlled

| Source of non-determinism | How it's pinned |
|---|---|
| Sampling temperature | `temperature: 0.0` hardwired |
| Sampling seed | Per-pass seed = HKDF(per-run nonce, role) |
| Wall-clock timestamps in report | `started_at`/`finished_at` are empty strings — not the time |
| Backend default state | `InferenceConfig` lives entirely in the prompt; no env-var smuggling |
| File-walk order | `walker` returns entries in lexicographic order |
| FileSet serialization | `seck-proto` is a fixed wire format; varint sizes; no padding |
| Sandbox profile | SHA3-256 of the profile is embedded; reports include `profile_sha3_256` |
| Model | SHA3-256 of the GGUF file is recorded (matches [[Models]] manifest) |

## Verifying reproducibility

```sh
seck analyze ./project --output=json > a.json
SECK_RUN_NONCE=$(jq -r '.invocation.nonce_sha3_256' a.json) \
  seck analyze ./project --output=json > b.json
diff <(jq 'del(.invocation.started_at, .invocation.finished_at)' a.json) \
     <(jq 'del(.invocation.started_at, .invocation.finished_at)' b.json)
# (empty diff)
```

To pin the nonce for repeated runs (auditor / reviewer flow):

```sh
SECK_RUN_NONCE=0123456789abcdef... seck analyze ./project
```

(The nonce is normally CSPRNG-derived per-run. `SECK_RUN_NONCE` is an override only — never set it for production analyses.)

## What's reported

Every report includes:

```json
{
  "invocation": {
    "nonce_sha3_256": "...",        // hash of the per-run nonce
    "started_at": "",                // empty for determinism
    "finished_at": "",
    "sandbox_mode": "B",
    "backend": "stub",
    "model": "/path/to/model.gguf",
    "model_sha3_256": "...",         // SHA3-256 of the GGUF file
    "temperature": 0.0,
    "seed": 42,
    "deterministic": true            // false if temperature != 0 or seed unset
  },
  "inputs": [
    { "path": "src/main.rs", "sha3_256": "...", "size": 1024, "type": "text" }
  ],
  "findings": [ ... ],
  "sandbox_attestation": {
    "platform": "linux",
    "sandbox_mode": "B",
    "profile_sha3_256": "...",
    "binary_sha3_256": "..."
  }
}
```

If `deterministic: true`, the report can be re-produced from the inputs + the nonce + the model. The `inputs` array's SHA3s anchor the bytes the LLM saw; `model_sha3_256` anchors the model; `profile_sha3_256` anchors the sandbox.

## What's NOT controlled

- **The LLM itself.** A new model release produces a different report. The SHA3 anchor catches this.
- **OS-level kernel behavior.** A new kernel release may change scheduler/scheduling timing slightly, but the LLM is deterministic at temperature=0 regardless.
- **Floating-point drift across hardware.** For most quantized GGUF models this is below the sampling threshold at temperature=0; for full-precision FP16 models on different GPUs there can be epsilon differences in logits that affect token choice at borderline probabilities. We've not observed this in practice with Q4_K_M quants; for FP16 we recommend pinning hardware.

## Bench harness (Plan 14)

`crates/seck-bench` runs the workspace against a corpus and tracks pass rates per model. Use:

```sh
seck-bench --corpus tests/corpus --model qwen3-7b-heretic --out report.html
```

Generates HTML scorecards. Useful for comparing model versions on identical inputs.

## See also

- [[Three Pass Pipeline]] — per-pass seed derivation
- [[Audit Log]] — what gets chained
- [[Releases]] — same-input-same-binary for the seck binary itself
