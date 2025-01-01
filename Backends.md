# Backends

seck ships four LLM backends; the right one depends on your hardware and how much trust you want in the binary.

| Backend | Crate / module | Hardware | Best for |
|---|---|---|---|
| **stub** | `seck-infer::stub` | none | tests, demos, wiring verification |
| **llama.cpp** | `seck-infer::llama_cpp` (feature-gated) | CPU + optional GPU | Linux/macOS; widest model support |
| **Ollama** | `seck-infer::ollama` (Unix-only) | what Ollama supports | when you already run `ollama` locally |
| **MLX** | `seck-infer::mlx` (macOS aarch64 only) | Apple Silicon GPU | M-series Macs |

Selection: `SECK_BACKEND=<name>` env var. Default is `stub` so the build is light by default.

## Stub

The deterministic fixture backend. Returns a fixed JSON report regardless of input. Used in every CI run; lets the workspace test the full pipeline without a model.

## llama.cpp

```sh
cargo build --release --workspace --features seck-infer/llama-cpp
SECK_BACKEND=llama-cpp SECK_MODEL_PATH=~/models/qwen3-7b.Q4_K_M.gguf \
  seck analyze ./project
```

The feature flag is off by default — enabling it links against libllama (~50 MB of native code). The FFI shim lives in `crates/seck-infer/src/llama_cpp.rs`; the build is gated so workspace builds without the feature are unaffected.

### Model recommendations

We track model recommendations in `crates/seck-models/recommended.toml`. Current picks lean toward uncensored variants ("heretic" lineage) at 7B–14B with Q4_K_M quantization. See [[Models]] for verification + install.

## Ollama

```sh
ollama serve &
SECK_BACKEND=ollama SECK_OLLAMA_MODEL=qwen3:7b seck analyze ./project
```

`seck-infer::ollama` talks to the Ollama daemon over a **pre-opened Unix-domain socket** (FD inherited from the launcher), not over HTTP. This is `cfg(unix)` because Windows analog (named pipes) isn't wired yet.

Why over a UDS FD and not localhost HTTP: opening a TCP socket to 127.0.0.1 inside the sandboxed reader requires `socket()` to be allowed by the seccomp filter, which we don't want. A pre-opened UDS FD is just a file descriptor — no new syscall capability required.

## MLX

```sh
cargo build --release --workspace --features seck-infer/mlx --target aarch64-apple-darwin
SECK_BACKEND=mlx SECK_MODEL_PATH=~/.mlx/qwen3-7b seck analyze ./project
```

The MLX backend spawns a separate Swift runner binary (so we don't link Swift into seck itself). The runner is launched by the orchestrator with the same sandbox-then-exec discipline as `seck-reader`. macOS Seatbelt allow-list includes the runner path; configurable via `SECK_INFER_BIN`.

## Adding a backend

The trait is in `crates/seck-plugin/src/lib.rs`:

```rust
pub trait LlmBackend: Send {
    fn name(&self) -> &'static str;
    fn load(&mut self, cfg: &InferenceConfig) -> anyhow::Result<()>;
    fn generate(&mut self, prompt: &str) -> anyhow::Result<String>;
}
```

Implement it, add a feature flag, register it under `cfg(feature = ...)` in `seck-infer/src/lib.rs`. The reader picks the active backend by env var (`SECK_BACKEND`); the dispatch is a small `match` in `seck-reader-priv::main`.

## Determinism contract

All backends MUST honor:

- `temperature = 0.0`
- `seed: u64` from `InferenceConfig`
- No external state (env vars, files outside the model path)

The pipeline asserts this by running each pass twice with the same seed and diffing the outputs. Backends that fail this check are not allowed in release builds.

## See also

- [[Models]] — install, verify, recommend
- [[Three Pass Pipeline]] — how the backend gets called three times per analysis
- [[Crypto]] — model signature verification
