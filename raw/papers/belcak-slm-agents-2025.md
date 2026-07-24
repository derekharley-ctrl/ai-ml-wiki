# Small Language Models are the Future of Agentic AI

**Authors:** Peter Belcak, Greg Heinrich, Shizhe Diao, Yonggan Fu, Xin Dong, Saurav Muralidharan, Yingyan Celine Lin, Pavlo Molchanov (NVIDIA Research)
**ArXiv:** 2506.02153
**DOI:** https://doi.org/10.48550/arXiv.2506.02153
**Submitted:** 2025-06-02 (v1); 2025-09-15 (v2)
**Category:** cs.AI
**License:** CC BY 4.0
**PDF:** https://arxiv.org/pdf/2506.02153
**Companion page:** https://research.nvidia.com/labs/lpr/slm-agents/
**Clipped:** 2026-07-24

---

## Abstract

The authors argue that small language models (SLMs) are "sufficiently powerful, inherently more suitable, and necessarily more economical for many invocations in agentic systems." While large language models excel at general conversation, agentic AI applications typically involve specialized, repetitive tasks where SLMs are better suited. The paper proposes heterogeneous systems combining multiple models when general-purpose conversational abilities are needed, presents a general LLM-to-SLM agent conversion algorithm, and discusses barriers to SLM adoption, emphasising the operational and economic benefits of the transition.

---

## Section Structure

### 1. Introduction
Establishes the emerging paradigm of agentic AI and questions whether large language models are necessary. Motivates the investigation into whether smaller, more efficient models can effectively serve as agents.

### 2. Background & Related Work
Reviews the landscape of agentic AI systems, LLM-to-SLM replacement trends, and existing case studies comparing model sizes across agent tasks.

### 3. Key Methods & Approaches

- **Fine-tuning techniques** for adaptation: LoRA, DoRA, parameter-efficient methods
- **Inference optimisation** strategies: quantization, pruning, specialised hardware
- **Tool use and function calling** capabilities in smaller models
- **Reasoning and multi-step planning** in smaller models

### 4. LLM-to-SLM Agent Conversion Algorithm
General procedure for replacing LLM components in an agentic system with appropriately fine-tuned or distilled SLMs while preserving task performance.

### 5. Case Studies

1. **MetaGPT replacement** — demonstrates SLM viability for complex multi-agent workflows
2. **Cradle** — illustrates deployment advantages
3. Additional comparisons across instruction-following and tool-use benchmarks

### 6. Security & Safety Considerations
Vulnerabilities, privacy implications, and trustworthiness factors when deploying smaller models in agentic contexts.

### 7. Practical Deployment Insights
Inference costs, latency trade-offs, and resource requirements for production deployment.

### 8. Conclusions & Future Directions
Summary of evidence supporting SLM adoption for agentic AI; open research questions.

---

## Key Findings

- Smaller models achieve comparable performance on many agentic tasks through targeted optimisation
- Deployment efficiency gains are substantial: reduced latency and computational requirements
- Fine-tuning and specialised training enable SLMs to handle complex agent reasoning
- Cost-benefit analysis favours smaller models for many production scenarios
- Heterogeneous systems (SLMs + LLMs) are the recommended production pattern

---

## Slug

`belcak-slm-agents-2025`
