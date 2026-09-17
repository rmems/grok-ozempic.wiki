# Getting Started

## Prerequisites

- Rust 1.88+ (`rust-version = "1.88"` in `Cargo.toml`, edition 2024)
- `just` for the developer verification recipes
- Python 3 for the export/helper scripts under `scripts/` (unittest fallback blocks are documented in `CLAUDE.md`)
- A local Grok-1 checkpoint is **not** required for build/verify flows

## Build

```bash
git clone https://github.com/rmems/grok-ozempic.git
cd grok-ozempic
cargo build --features cli
```

CLI commands live behind the `cli` feature (`clap`, `anyhow`).

## Verify (no checkpoint needed)

Named verification tiers (`just` required); `check`, `test`, `build`, `ci`, and `doctor` need no multi-GiB checkpoints:

```bash
just --list            # discover all recipes
just check             # fast fmt + clippy (--features cli) while iterating
just test              # Rust CLI tests + Python script unittests
just build             # cargo build --all-targets --all-features --locked
just ci                # local pre-PR parity with GitHub Actions
just doctor            # env/tool/path diagnosis (advisory exit 0)
```

Docker image builds and real quant pilots stay out of default `ci`.

## SAAQ metadata pipeline (no weight values)

The first CLI path plans and validates structural metadata only — it does **not** stream or quantize weight payloads:

```bash
cargo run --features cli -- validate-ingest --manifest dissect/grok-1/baseline.json
cargo run --features cli -- smoke-grok1 --manifest dissect/grok-1/baseline.json --output-root /tmp/grok1-smoke --dry-run
cargo run --features cli -- convert-grok1 --manifest dissect/grok-1/baseline.json --output-root /tmp/grok1-artifact --dry-run
cargo run --features cli -- validate-grok1-artifact --manifest dissect/grok-1/baseline.json \
  --artifact-index /tmp/grok1-artifact/artifact.index.json \
  --plan-fingerprints /tmp/grok1-artifact/plan_fingerprints.json \
  --output-root /tmp/grok1-validation
```

The combined sprint path is documented in `docs/grok1-saaq-artifact-flow.md`. The checked-in `dissect/grok-1/baseline.json` is a minimal v1 reference manifest; the authoritative source is the upstream `xai-dissect` repo.

## GOZ1 packing (real quantization)

The second CLI path reads actual weight values and streams them through `run_quantization` into a GOZ1 file:

```bash
cargo run --features cli -- quantize-goz1 \
  --input-dir "$GROK1_NPY" \
  --output "$GROK1_ARTIFACTS/grok1-first-embed.goz1" \
  --manifest "$GROK1_MANIFEST" \
  --input-format npy \
  --verify
```

`quantize-goz1` accepts **safetensors** or a flat **`.npy`** directory only. Official Grok-1 **pickle** shards are not accepted — export them first with `scripts/export_grok1_embedding_npy.py` (see README; export tooling is tracked in GitHub #37 / Linear RM-189).

## Next steps

- [Architecture](Architecture) — how the crate is organized and how the GOZ1 format works.
- [Glossary](Glossary) — SAAQ, GOZ1, ternary SNN encoding, precision tiers.
