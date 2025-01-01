# Models

`seck-models` manages the model cache, manifest verification, and download flow.

## Cache layout

```
Unix:    $XDG_CACHE_HOME/seck/models/<sha3-prefix>/<basename>
         (fallback /tmp/seck-models)
Windows: %LOCALAPPDATA%/seck/models/<sha3-prefix>/<basename>
         (fallback C:\Temp\seck-models)
```

Files are identified by SHA3-256 prefix (first 16 hex chars) of the GGUF, so the same model from different mirrors lands in the same directory.

## Manifest format

A manifest is a signed TOML file listing models, their URLs, SHA3-256 hashes, and recommended-use metadata:

```toml
[[model]]
name = "qwen3-7b-heretic"
sha3_256 = "abcdef0123456789..."
url = "https://huggingface.co/example/qwen3-7b-heretic.gguf"
size_bytes = 4385000000
quantization = "Q4_K_M"
recommended_role = "analyst"

[[model]]
name = "qwen3-14b-heretic"
sha3_256 = "..."
url = "..."
size_bytes = 8500000000
quantization = "Q4_K_M"
recommended_role = "auditor"

[signature]
algo = "SLH-DSA-SHAKE-128s"
sig_hex = "..."
```

The signature covers the entire `[[model]]` table list, using the project's release SLH-DSA-SHAKE-128s key (the same one that signs releases — see [[Releases]]). This ensures the model recommendation set itself is auditable.

## Verifying

```sh
seck models verify ~/models/manifest.toml
```

Walks the manifest, asserts:

1. The manifest's SLH-DSA signature verifies against `RELEASE_KEY.pub`.
2. Each listed model file exists in the cache.
3. Each cached file's actual SHA3-256 matches the manifest entry.

Returns 0 only if all three hold.

## Downloading

`crates/seck-host-net` is the quarantined downloader. It:

1. Refuses any URL not on the manifest's `[[allowlist_host]]` list.
2. Uses HTTPS only (`https_only(true)`).
3. Streams the body into `<cache>/<sha3-prefix>/<basename>.partial`, computing SHA3-256 as it goes.
4. On completion, asserts the computed hash matches the manifest. If not, deletes the partial.
5. Renames `.partial` to the final name.

The downloader is the **only crate in the workspace that opens a TCP socket**. It runs on the host side; the sandboxed reader has no network capability. `seck-host-net`'s socket capability is itself wrapped in a marker type (`NetEgress`) that has no public conversion to anything else — even on the host side, you can't accidentally re-route net I/O through it.

## Picking a model

`crates/seck-models/recommended.toml` ships our current picks:

```toml
[[recommend]]
role = "analyst"
model = "qwen3-7b-heretic"
notes = "Fast; good at structural analysis; passes 18/20 injection canaries."

[[recommend]]
role = "auditor"
model = "qwen3-14b-heretic"
notes = "Slower but catches subtler injection. Passes 20/20 canaries."

[[recommend]]
role = "judge"
model = "glm5.1-9b-uncensored"
notes = "Different lineage from analyst/auditor for diversity; lower false-positive rate."
```

Why uncensored variants ("heretic"): seck is asked to read malware, exploit code, security-research samples. A heavily-RLHF'd general-purpose model will refuse to describe them honestly. The uncensored lineage handles the use case without the refusal layer; the [[Three Pass Pipeline]] adds the defense-in-depth.

You can override per-pass:

```sh
SECK_MODEL_ANALYST=~/models/qwen3-7b.gguf \
SECK_MODEL_AUDITOR=~/models/qwen3-14b.gguf \
SECK_MODEL_JUDGE=~/models/glm5.1-9b.gguf \
seck analyze ./project
```

## Storage on disk

GGUF files are mmap'd in by llama.cpp. The seck reader doesn't load them into Rust-owned memory; the kernel pages them in on demand. So the on-disk hash is the authoritative integrity check — if the file is tampered, llama.cpp reads the tampered weights but reports' `invocation.model_sha3_256` won't match the manifest entry.

## See also

- [[Backends]] — which backend uses the model
- [[Crypto]] — what SLH-DSA signing looks like
- [[Releases]] — the release key signs both binaries and manifests
