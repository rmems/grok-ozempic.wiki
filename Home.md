# grok-ozempic wiki

![A dense layered block of weights passing through a narrowing channel and emerging as fewer orderly blocks](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

**Project status:** The maintainer has paused work while continuing to study machine learning.

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/grok-ozempic?branch=main)

**Experimental out-of-core Grok-1 quantization with measured routing and residual-fidelity tradeoffs.** The crate turns heavyweight MoE checkpoints into a spiking-friendly representation using ternary SNN encoding, with FP16 conversion or passthrough where routing-critical tensors must stay protected. Grok-1 is the reference family; the planner and alignment engine are reusable.

> Think of it as Ozempic for Grok — less bulk, with a measured routing tradeoff rather than a guaranteed free lunch.

| | |
|--|--|
| **Crate** | `grok-ozempic` **0.3.0** |
| **Tip (main)** | [`4a9a1a1`](https://github.com/rmems/grok-ozempic/commit/4a9a1a18811b2daf834911d246c55a3568adfcab) — *feat: consume myelin-accelerator 0.2.0 (#149)* |
| **Rust** | edition 2024, `rust-version = "1.88"` |
| **Features** | `default = []`, `cli` (clap/anyhow binary), `myelin` (`myelin-accelerator` 0.2.0 host packer), `cuda` (`myelin` + `myelin-accelerator/cuda`) |
| **License** | Apache-2.0 OR MIT |
| **Repo** | https://github.com/rmems/grok-ozempic |

## Pages

| Page | What it covers |
|------|----------------|
| [Getting-Started](Getting-Started) | Build, verify, SAAQ metadata CLI, GOZ1 quantize |
| [Architecture](Architecture) | Manifest → selection → backend → myelin; three-pass stream; GOZ1 |
| [Glossary](Glossary) | SAAQ, GOZ1, ternary SNN, precision tiers, dry-run |

## Public API at a glance

Library re-exports (see `src/lib.rs`): `HybridModel`, `BackendKernel` / `LocalBackend` / `MyelinBackend`, `DryRunPlanner`, inventories and profiles, `DissectManifest`, `OzempicMoE`, `quantize_f32` / `quantize_f16`, `run_quantization`, pack writer/reader helpers, and related types.

CLI binary `grok-ozempic` (requires `--features cli`): `validate-ingest`, `smoke-grok1`, `convert-grok1`, `validate-grok1-artifact`, `artifacts`, `quantize-goz1`.

## Ownership boundary

| Piece | Owner |
|-------|--------|
| Manifest classification, selection, GOZ1, streaming orchestration | **this crate** |
| Reusable host/CUDA bitpacking and packed ternary GEMV | [`Limen-Neural/myelin-accelerator`](https://github.com/Limen-Neural/myelin-accelerator) |
| Authoritative Grok-1 manifests | [`rmems/xai-dissect`](https://github.com/rmems/xai-dissect) |

`MyelinBackend::pack_ternary` is live under the `myelin` feature (host `bitpacking::pack_ternary_bytes`). Live `quantize-goz1` still calls `quantizer.rs` **directly** — same math as `LocalBackend`, not dispatched through the trait. Do not report myelin/CUDA as the backend for a GOZ1 pack today.

---

## Latest documentation refresh

- [Maintenance status and developer tooling](Getting-Started#maintenance-status-and-developer-tooling)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/grok-ozempic?branch=main)
- [Repository revision reviewed](https://github.com/rmems/grok-ozempic/tree/63f09d2b5cdfc7dd9fae81477f1faf3d05ebc6bc)

*Wiki updates by Codex (OpenAI).*
