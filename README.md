# vla-edge-lab

**A hands-on lab for making small Vision-Language-Action (VLA) models efficient
enough for the edge — and measuring what compression actually costs over a task
horizon.**

> ⚙️ **This is a hands-on, implementation-first project (注重实操).** The point is
> to actually *run, compress, and measure* VLAs on a real benchmark — not to
> survey papers. Every claim here comes from a number we produced and verified,
> not from a citation. Plumbing and reproducibility are first-class.

## Why

A VLA is, mechanically, a **multi-step action agent**: it emits an action, the
world advances, it emits the next one, for tens of steps per task. Two things I
established in earlier projects predict something specific about compressing it:

- **Reliability compounds (p^N).** Per-step accuracy multiplies over a horizon —
  a small per-action degradation becomes a large end-of-task one
  ([tool-agent-lab](../tool-agent-lab)).
- **Quantization's cost shows up at the capability margin**
  ([tiny-llm-quant-ablation](../tiny-llm-quant-ablation)).

Put together → the **central hypothesis** of this lab:

> **Quantizing a VLA hurts LONG-horizon task success disproportionately more than
> short tasks — the per-step degradation from compression compounds over the
> action sequence.** Per-step / averaged metrics under-report the real cost at
> the edge.

The OpenVLA baseline already *hints* at the horizon effect: LIBERO success is
~85 on Spatial/Object but only **53.7 on Long** before any compression.

## Honest scope

VLA quantization is a **crowded, hot area** (EaqVLA, QVLA, QuantVLA, HBVLA,
DyQ-VLA, …) pushing OpenVLA to W4A4 and below. This lab does **not** try to beat
those SOTA quant *methods*. Its edge is a specific, under-asked *question* —
**how compression interacts with horizon** — measured by execution (task success
per suite), with the rigor of verify-don't-assume and failure dumps.

## Setup

- **Sim-only** for now (no Jetson hardware yet) — Jetson deployment is a later phase.
- **Model:** OpenVLA-7B (standard open baseline). **Benchmark:** LIBERO (Spatial /
  Object / Goal / Long). **Compute:** single modern GPU.

## Plan

See [`ROADMAP.md`](ROADMAP.md). In short:
1. **Phase 0 (gate):** reproduce the OpenVLA-7B LIBERO baseline; confirm Long ≪ others.
2. **Phase 1:** quantize (INT8 → INT4, GPTQ) and re-measure **per suite** — does
   the success drop grow with horizon? Plot degradation vs task length.
3. **Later:** distillation, speculative decoding / action chunking, Jetson deploy.

## Lineage

Sequel in a deliberate breadth→depth arc: from-scratch LLM → quantization →
tool-calling agents → **VLA edge efficiency**. This is the first project aimed
squarely at the embodied-AI / efficient-models thesis.
