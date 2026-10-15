# Glossary

## SAAQ — Spiking Adaptive Activity Quantization

Terminology coined by this project's creator. In the CLI, "SAAQ metadata" names the structural planning/index pipeline (`validate-ingest`, `smoke-grok1`, `convert-grok1`, `validate-grok1-artifact`). It is **not** shorthand for a GOZ1 weight file.

## saaq-g1-v0

Artifact format from `convert-grok1`: `manifest.used.json`, `artifact.index.json`, `plan_fingerprints`, warnings, summary. Metadata only — no weight payloads (`GROK1_ARTIFACT_FORMAT` in `src/artifact.rs`).

## GOZ1

Packed-checkpoint container (not GGUF), little-endian. Written by `quantize-goz1` / `weight_pack.rs`. Current writes: **GOZ1 v3** (per-tensor `gif_threshold` + applied threshold). v2 added reconstruction `scale` + sentinel `0x5CA1E021`.

## Ternary SNN encoding

For `ternary_snn` candidates: `τ = gif_threshold × rms(layer)`. Reconstruction scale is stored per tensor so `value = scale × payload` works without the original checkpoint.

## Precision tiers

From the xai-dissect manifest (`precision.rs`):

- `preserve` — protected (routers/norms when `protect_*` defaults apply)
- `fp16` — FP16 passthrough (`half` crate)
- `ternary_snn` — ternary SNN quantization candidates

## Manifest

JSON from `xai-dissect` with segment-anchored glob rules. Loader hard-fails on invalid data. Resolution: `--manifest` → `GROK_OZEMPIC_MANIFEST` → opt-in embedded baseline → legacy `router_patterns` fallback.

## Dry run

CLI `--dry-run` on `convert-grok1` / `smoke-grok1` writes metadata without large payloads. Distinct from `DryRunPlanner` / `DryRunReport` in `dry_run.rs` (maps tensors to planned `OperationKind` calls; no weight payloads).

## BackendKernel / MyelinBackend

Deployable kernel trait in `backend.rs`. `LocalBackend` wraps CPU `quantizer.rs`. With feature `myelin`, `MyelinBackend::pack_ternary` uses `myelin-accelerator` 0.2.0 host bitpacking; other methods return `BackendNotAvailable`. Live `quantize-goz1` does **not** dispatch through the trait today.

## Out-of-core

Three-pass stream in `stream.rs`: one tensor at a time via `memmap2`.

## Route preservation

Routing-accuracy invariant under quantization; measured by `scripts/route_preservation_*`.

## Grok-1 checkpoint formats

- **Pickle shards** — official `xai-org/grok-1` JAX frames; export scripts only; **not** `quantize-goz1`
- **Safetensors / `.npy` dir** — only inputs `quantize-goz1` accepts

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`4a9a1a1`](https://github.com/rmems/grok-ozempic/commit/4a9a1a18811b2daf834911d246c55a3568adfcab) (crate `0.3.0`).* 
