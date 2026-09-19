# grok-ozempic wiki

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/grok-ozempic?branch=main)

**grok-ozempic** — SNN-inspired quantization for Grok-scale Mixture-of-Experts models. Thin down the weights without compromising routing accuracy. Think of it as Ozempic for Grok: less bulk, same routing story.

The crate (v0.3.0, crate name `grok-ozempic`) turns heavyweight Grok checkpoints into a spiking-friendly representation using a ternary SNN encoding with FP16 passthrough where necessary.

## Pages

- [Getting Started](Getting-Started) — build, verify, and run the CLI quickstart.
- [Architecture](Architecture) — project structure, components, GOZ1 format, and the streaming quantization pipeline.
- [Glossary](Glossary) — key terms: SAAQ, GOZ1, ternary SNN encoding, precision tiers, and more.

## Repository

<https://github.com/rmems/grok-ozempic>

## License

Apache-2.0 OR MIT.
