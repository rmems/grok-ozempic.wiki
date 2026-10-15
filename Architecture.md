# Architecture

grok-ozempic is the Grok-1-specific quantization and orchestration layer. It classifies tensors, plans quantization, streams out-of-core through a three-pass pipeline, and writes GOZ1 packed checkpoints. CUDA kernel ownership lives in `myelin-accelerator`, not here.

## Five-minute path

```mermaid
flowchart TB
    MAN["xai-dissect manifest JSON<br/>preserve / fp16 / ternary_snn"] --> RES["stream::resolve_manifest"]
    RES --> SEL["selection.rs + precision::decide<br/>V2 unmatched names hard-error"]
    SEL --> DRY["DryRunPlanner<br/>OperationKind + coverage JSON<br/>(no weight payloads)"]
    SEL --> STREAM["run_quantization / stream.rs<br/>three-pass out-of-core"]
    STREAM --> Q["quantizer.rs<br/>(direct call today)"]
    DRY --> BK["BackendKernel trait"]
    BK --> LB["LocalBackend → quantizer.rs CPU"]
    BK --> MB["MyelinBackend<br/>pack_ternary via myelin 0.2.0 host<br/>other methods BackendNotAvailable"]
    Q --> GOZ1[("GOZ1 pack file")]
    MB -. future FFI seam .-> MY["Limen-Neural/myelin-accelerator<br/>host pack live; CUDA GEMV open (#9)"]
```

## Project structure

```text
src/
  lib.rs                 — crate docs, public re-exports
  types.rs               — HybridConfig, QuantizationConfig, TensorPrecision, …
  error.rs               — GrokOzempicError
  artifact.rs            — saaq-g1-v0 metadata conversion (ConvertOptions, SmokeOptions)
  core/
    manifest.rs          — DissectManifest load/validate; embedded baseline
    selection.rs         — glob rules; legacy router_patterns fallback
    precision.rs         — preserve / fp16 / ternary_snn
    stream.rs            — three-pass pipeline; run_quantization; resolve_manifest
    quantizer.rs         — ternary SNN quantize_f32 / quantize_f16
    weight_pack.rs       — GOZ1 writer (PackStreamWriter)
    weight_pack_read.rs  — GOZ1 reader / verify_pack_file
    backend.rs           — BackendKernel, LocalBackend, MyelinBackend
    dry_run.rs           — DryRunPlanner / DryRunReport
    inventory.rs / grok1_* / models/ — inventories and ModelProfile
    ozempic.rs / alignment.rs / projector.rs / npy.rs / saaq.rs / …
  reports/               — dry-run report schema, validation, writers
  bin/grok-ozempic/      — CLI (clap): ValidateIngest, ConvertGrok1, SmokeGrok1,
                           ValidateGrok1Artifact, Artifacts, QuantizeGoz1
```

Supporting: `scripts/` (pickle→`.npy` export, route-preservation, multiblock experiments), `dissect/grok-1/` (non-authoritative reference manifests), `docs/` (ARCHITECTURE, goz1-format, saaq flow, …).

## Manifest-driven classification

`manifest.rs` loads JSON from `xai-dissect` and hard-fails on invalid schema, naming, or tier strings. Resolution (`stream::resolve_manifest`):

1. explicit config path / CLI `--manifest`
2. nonempty `GROK_OZEMPIC_MANIFEST`
3. embedded Grok-1 baseline **only if** `use_embedded_baseline` / `--use-embedded-baseline` (default off)
4. `Ok(None)` → selection falls back to legacy `router_patterns` (not part of `resolve_manifest` itself)

## Three-pass streaming pipeline

Out-of-core (`stream.rs`, `memmap2`): only one tensor in memory at a time.

1. **Manifest pass** — scan shards, metadata only  
2. **Header pass** — write GOZ1 header + tensor table  
3. **Data pass** — map, quantize or passthrough, stream payload bytes  

## Ternary SNN + GOZ1

For `ternary_snn`: `τ = gif_threshold × rms(layer)` (`quantizer.rs`).

GOZ1 is this project's packed-checkpoint container (not GGUF), little-endian. Writer/reader: `weight_pack.rs` / `weight_pack_read.rs`. Current writes use **GOZ1 v3** (per-tensor `gif_threshold` + applied threshold). v2 added `scale: f32` + sentinel `0x5CA1E021`. See `docs/goz1-format.md`.

## Two CLI paths

| Path | Commands | Reads weights? |
|------|----------|----------------|
| SAAQ metadata | `validate-ingest`, `smoke-grok1`, `convert-grok1`, `validate-grok1-artifact` | Index/metadata only (may hash shards if `checksums.json` present) |
| GOZ1 real quant | `quantize-goz1` | Yes — **safetensors** or flat **`.npy`** only (not pickle) |

## Backend / myelin (0.3.0 @ 4a9a1a1)

| Piece | Status |
|-------|--------|
| `BackendKernel` trait | Live API surface |
| `LocalBackend` | Wraps CPU `quantizer.rs` |
| `MyelinBackend` + feature `myelin` | Optional dep `myelin-accelerator = "0.2.0"`; `pack_ternary` uses host `bitpacking::pack_ternary_bytes`; other methods `BackendNotAvailable` |
| Feature `cuda` | Enables `myelin` + `myelin-accelerator/cuda` (outside CPU CI) |
| Live `quantize-goz1` | Calls `quantizer.rs` **directly** — not via the trait |

A green SAAQ metadata report is not a weight-fidelity experiment. A GOZ1 file is not a myelin benchmark.

---

*Refreshed 2026-10-15 by Wiki Keeper (Grok Bot) from code at `main` @ [`4a9a1a1`](https://github.com/rmems/grok-ozempic/commit/4a9a1a18811b2daf834911d246c55a3568adfcab) (crate `0.3.0`).* 
