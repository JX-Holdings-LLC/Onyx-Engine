# Onyx Engine capability review

Reviewed 2026-12-20. These are candidates for evaluation. Existing behavior in the [README](../README.md) remains the baseline. No release is assigned.

Onyx Engine serves a single local model through a supervised process. Keep scheduling, downloads, peer routing, agent policy and model selection in the caller or supervisor.

## Work list

- [ ] **1. Compatibility fixtures** Test supported GGUF or explicitly converted weights for Nemotron 3.5 Bolt E2B, Qwen4-35B-A3B, Liquid LFM3 and Muse Glimmer 1.5. Record unsupported architectures and projectors explicitly.

- [ ] **2. Typed decisions** Compare T-Decision-1 and Clef-omni against /v1/systemone semantics. Check label ordering, probability normalization, calibration and unsupported input modes. Require compatible scoring semantics.

- [ ] **3. Embeddings** Evaluate EmbeddingGemma 2 with correct pooling, normalization and dimensions. Track text and multimodal support separately. Reject missing projectors and unsupported modalities.

- [ ] **4. Tool fidelity** Exercise chat templates, multiple tool calls, streaming argument fragments and structured JSON. Preserve call IDs and validate stop behavior with malformed output.

- [ ] **5. Measurement** Expose effective context, backend, quantization, model identity, token timing and memory pressure. Benchmark CPU and available GPU builds with fixed prompts, cold and warm runs.

- [ ] **6. Cache isolation** Measure prefix reuse, cancellation and cache eviction. Verify session boundaries, clear state on model change and report unavailable cache counters explicitly.

- [ ] **7. Backend readiness** Compare llama.cpp builds and supported acceleration paths before promotion. Record load failure, unsupported tensor types and out-of-memory diagnostics without automatic precision changes.

## Closing an item

Record the tested version, environment, evidence link and result for each item. Mark it verified, proposed, deferred or declined with a reason. Split implementation work into focused issues. Recheck affected results when a dependency or contract changes.
