# Roadmap

Hands-on, gated phases. Each phase must produce a verified number before the next
begins (no moving on from un-reproduced results).

## Phase 0 — baseline gate  ⬅ current
**Goal:** OpenVLA-7B running on LIBERO on our GPU, reproducing the published
baseline well enough to trust the harness.
- [ ] Install LIBERO + OpenVLA; load `openvla-7b`.
- [ ] Run a small eval (e.g. 10–20 rollouts/task) on each of the 4 suites.
- [ ] Reproduce the shape: Spatial/Object/Goal high (~80s), **Long low (~54)**.
- [ ] Record latency (Hz) and memory at BF16 — the edge starting point.
**Gate:** numbers are in the right ballpark and the harness is reproducible.

## Phase 1 — quantization × horizon  (the research question)
**Goal:** does compression's harm compound over horizon?
- [ ] Quantize OpenVLA: INT8 (easy) → INT4 (GPTQ).
- [ ] Re-run LIBERO **per suite** at each precision.
- [ ] Plot **success drop vs task horizon** (Spatial/Object/Goal vs Long).
- [ ] Test the hypothesis: Δsuccess(Long) ≫ Δsuccess(short) under quantization.
- [ ] Dump failures: are the new failures earlier in the episode, or only at the tail?
**Deliverable:** a clean horizon-decomposed degradation curve + the verdict.

## Later phases (sketch)
- **Distillation** — small/tiny VLA student from the 7B teacher; same horizon eval.
- **Throughput** — action chunking / speculative decoding for real-time control rate.
- **Jetson** — once the sim story holds and hardware is available, deploy + measure.

## Method principles (carried over)
- Score by **execution** (task success), per suite, never a single average.
- **Verify-don't-assume**: reproduce before concluding; dump failures, don't trust aggregates.
- **No silent caps**: if rollouts/trials are reduced for speed, say so.
- Honest bounds: separate "what we measured" from "what we claim".
