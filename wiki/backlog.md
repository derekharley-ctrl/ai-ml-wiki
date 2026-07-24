# Wiki Backlog

_Maintained by Claude. Add items here; work through them in future sessions._
_Format: priority tier → topic → why it matters → suggested source (if known)_

---

## Priority 1 — Foundational gaps (needed to understand existing wiki properly)

### Concepts to write (no source needed — derive from existing wiki knowledge)

- **Backpropagation & Gradient Descent** — the engine room of all training; how weight updates are computed from loss. Without this, "training" is a black box.
- **Loss Functions** — what the model is actually optimising (cross-entropy for next-token prediction; others for classification, RL, etc.).
- **Batch Size, Learning Rate & Schedulers** — the primary training knobs; understanding these makes sense of almost every training discussion.
- **Overfitting vs. Generalisation** — foundational ML concept; why models fail on new data; regularisation as the response.

### Concepts with source candidates

- **GPU Architecture & CUDA** — ZERO references in wiki or raw files; critical gap since CUDA underlies all training and inference. VRAM, Tensor Cores, memory bandwidth, CUDA kernels.
  - Suggested source: Tim Dettmers — "Which GPU for Deep Learning" (bitsandbytes blog); Andrej Karpathy — "Let's build the GPT Tokenizer" / GPU talks.
- **Mixed Precision Training (BF16/FP16/FP8)** — how training runs in lower precision without diverging; loss scaling; why BF16 is preferred over FP16.
  - Suggested source: NVIDIA mixed precision training guide; DeepSeek-V3 technical report (FP8 section, already ingested partially).

---

## Priority 2 — Compute & infrastructure

- **Parallelism Strategies** — data parallelism, tensor parallelism, pipeline parallelism, sequence parallelism; how large models span thousands of GPUs.
- **ZeRO Optimisation (DeepSpeed)** — shards optimizer states, gradients, parameters; enables training models larger than single-GPU memory.
  - Suggested source: Rajbhandari et al. "ZeRO: Memory Optimizations" (2020).
- **Gradient Checkpointing** — trading compute for memory by recomputing activations on the backward pass.
- **KV Cache (standalone page)** — currently covered across Inference and Context Window pages but warrants its own page given its centrality to serving.

---

## Priority 3 — Inference & deployment

- **Temperature & Sampling (top-k, top-p, nucleus)** — how the model selects which token to generate; the knobs that control creativity vs. determinism.
- **Speculative Decoding** — draft model + verifier pattern; 2–3× inference speedup at no quality cost.
- **Beam Search** — deterministic decoding alternative to sampling; still used in translation and some structured generation.
- **Continuous Batching (vLLM)** — dominant production serving strategy; how requests are dynamically batched as slots free.

---

## Priority 4 — Training dynamics

- **Regularisation** — dropout, weight decay, early stopping; preventing overfitting.
- **Activation Functions** — ReLU, GELU, SiLU/Swish; why LLMs moved away from ReLU; gated activations.
- **Layer Normalisation & RMSNorm** — stabilising training; why RMSNorm has largely replaced LayerNorm in frontier models.
- **Residual Connections (skip connections)** — why deep networks train at all; gradient flow; relationship to the residual stream in transformers.

---

## Priority 3b — Local inference ecosystem (gap revealed by LocalLLaMA thread)

- **Local Inference Ecosystem** — llama.cpp (GGUF runtime, CPU/GPU), vLLM (high-performance GPU server), ollama (user-friendly wrapper), LM Studio (GUI). These are the runtimes that actually load and run models; understanding them makes LocalLLaMA discussions readable.
- **GGUF Format & Quantization Naming Scheme** — the file format llama.cpp uses; Q4_K_M, Q6_K_XL, Q4_XS etc. are GGUF-specific naming conventions for K-quant variants. AWQ and GPTQ are separate formats used with vLLM/HuggingFace transformers.
- **AWQ (Activation-aware Weight Quantization)** — quantization method that uses calibration data to identify which weights matter most before rounding; produces better quality than naive INT4.
- **Prefix Caching / KV Cache Reuse** — when the same prompt prefix (e.g., system prompt, documentation) is sent repeatedly, the KV cache for those tokens can be stored and reused. Major inference speedup for agentic workloads. Currently mentioned in Inference/Context Window pages but warrants deeper coverage.
- **CPU Offloading** — running some model layers on system RAM when VRAM is insufficient; much slower (system RAM bandwidth ~50 GB/s vs GPU VRAM ~2–3 TB/s) but enables models that don't fully fit on GPU.
- **Imatrix / Calibration-based Quantization** — using a representative dataset to identify which weights are most sensitive to precision loss before quantizing; Unsloth's "UD quants" use this approach; produces measurably better quality than uncalibrated quantization at the same bit depth.
- **Agentic Coding Tools** — OpenCode, AiderDesk, Hermes, openclaw; software frameworks that wrap LLMs with file system access, code execution, and tool-calling for software development tasks. Related to [[AI Agents]].
- **Multimodal Projection (mmproj)** — the auxiliary model file that maps image features into the LLM's token embedding space; required alongside the base model for vision support in llama.cpp.

## Priority 5 — Sources to ingest (no page exists yet)

| Source slug | What it covers | Why now |
|---|---|---|
| `dettmers-gpu-guide-2023` | GPU selection, VRAM, compute for ML | Fills the CUDA/GPU gap |
| `rajbhandari-zero-2020` | ZeRO optimisation, DeepSpeed | Underpins all large-model training discussion |
| `vaswani-attention-2017` | Already ingested — but backprop/optimisation section worth revisiting | — |
| `karpathy-makemore-2022` | Already in sources list; backprop from scratch | Backprop concept page |
| `ba-layernorm-2016` | Layer Normalisation original paper | Fills LayerNorm/RMSNorm gap |

---

## Ongoing sweeps (check each session)

- **Sebastian Raschka** (Ahead of AI): https://magazine.sebastianraschka.com
- **Nathan Lambert** (Interconnects): https://nathanlambert.substack.com
- **Cameron Wolfe** (Deep Learning Focus): https://cameronrwolfe.substack.com
- **DeepLearning.AI The Batch**: https://deeplearning.ai/the-batch

_Last sweep: 2026-04-12 (last log entry). Next sweep due: current session._

---

## Completed items (archive)

_Move items here when their wiki page is written and indexed._

- ~~Pre-Training~~ — written 2026-06-02
- ~~Inference~~ — written 2026-06-02
- ~~Quantization~~ — written 2026-06-02
- ~~Distillation~~ — written 2026-06-02
- ~~Context Window~~ — written 2026-06-02
- ~~Tokenization~~ — written 2026-06-02
