# Getting Started

## Prerequisites

- Rust 1.88+ (`rust-version = "1.88"`, edition 2024)
- `just` for developer verification recipes
- Python 3 for scripts under `scripts/`
- A local Grok-1 checkpoint is **not** required for build/verify

## Build

```bash
git clone https://github.com/rmems/grok-ozempic.git
cd grok-ozempic
cargo build --features cli
```

Optional: `--features myelin` (or `cli,myelin`) to exercise `MyelinBackend::pack_ternary` against published `myelin-accelerator` 0.2.0 host packing. Repo-map / CI guidance for full tests: `cargo test --all-targets --features cli,myelin`.

## Verify (no checkpoint)

```bash
just --list
just check             # fmt + clippy (--features cli)
just test              # Rust CLI tests + Python script unittests
just build             # cargo build --all-targets --all-features --locked
just ci                # local pre-PR parity with GitHub Actions
just doctor            # env/tool/path diagnosis
```

## SAAQ metadata pipeline (no weight payloads)

```bash
cargo run --features cli -- validate-ingest --manifest dissect/grok-1/baseline.json
cargo run --features cli -- smoke-grok1 --manifest dissect/grok-1/baseline.json --output-root /tmp/grok1-smoke --dry-run
cargo run --features cli -- convert-grok1 --manifest dissect/grok-1/baseline.json --output-root /tmp/grok1-artifact --dry-run
cargo run --features cli -- validate-grok1-artifact --manifest dissect/grok-1/baseline.json \
  --artifact-index /tmp/grok1-artifact/artifact.index.json \
  --plan-fingerprints /tmp/grok1-artifact/plan_fingerprints.json \
  --output-root /tmp/grok1-validation
```

Combined path: `docs/grok1-saaq-artifact-flow.md`. Checked-in `dissect/grok-1/baseline.json` is a minimal v1 reference; authoritative manifests come from `xai-dissect`.

## GOZ1 packing (real quantization)

Official Grok-1 pickle shards are **not** accepted by `quantize-goz1`. Export first (e.g. `scripts/export_grok1_embedding_npy.py`), then:

```bash
cargo run --features cli -- quantize-goz1 \
  --input-dir "$GROK1_NPY" \
  --output "$GROK1_ARTIFACTS/grok1-first-embed.goz1" \
  --manifest "$GROK1_MANIFEST" \
  --input-format npy \
  --verify
```

Accepts **safetensors** or a flat **`.npy`** directory only.

## Next steps

- [Architecture](Architecture) — ownership map, stream, GOZ1, myelin seam  
- [Glossary](Glossary) — SAAQ, GOZ1, ternary SNN, precision tiers  

---

## Maintenance status and developer tooling

The maintainer has paused work on the project. Follow the current README and checked-in Cargo manifests for local builds and developer verification. Older development-tooling instructions can refer to integrations removed from the repository. The README documents the quantization backend boundary and the verification commands that still apply.

[README.md](https://github.com/rmems/grok-ozempic/blob/63f09d2b5cdfc7dd9fae81477f1faf3d05ebc6bc/README.md) | [Cargo.toml](https://github.com/rmems/grok-ozempic/blob/63f09d2b5cdfc7dd9fae81477f1faf3d05ebc6bc/Cargo.toml)
