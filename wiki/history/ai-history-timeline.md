---
title: "AI History Timeline"
type: history
tags: [history, timeline, overview, deep-learning, transformers, ai-winters]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017, kaplan-scaling-laws-2020, hoffmann-chinchilla-2022, ouyang-instructgpt-2022]
related: [[Transformer Architecture]], [[Scaling Laws]], [[RLHF]], [[Attention Mechanism]], [[Deep Learning Revolution]], [[AI Winters]], [[Transformer Era]]
status: draft
---

## Summary

AI has a 75-year history punctuated by two major "winters" (funding collapses), a slow machine learning renaissance through the 1990s–2000s, an inflection point in 2012 with deep learning on ImageNet, and a second inflection in 2017 with the Transformer. The current era (2020–present) is defined by foundation models, emergent capabilities at scale, and the industrialization of alignment.

## Key Points

- AI's foundational ideas (neurons, learning, search) emerged in a burst: 1943–1958.
- Two AI winters (1974–1980, 1987–1993) each followed a cycle of overpromising then under-delivering.
- Deep learning was effectively reinvented three times before sticking — Rosenblatt (1958), Rumelhart (1986), Hinton (2006).
- AlexNet (2012) is the single clearest discontinuity in modern AI: the moment deep learning became the default.
- The Transformer (2017) eliminated recurrence and set the stage for everything that followed.
- Scale — not architecture novelty — became the dominant lever after 2018.
- Alignment became a serious research discipline after InstructGPT (2022) showed RLHF works at scale.
- The 2022–2023 period (ChatGPT, GPT-4) is the first time AI became a mass consumer phenomenon.

## Detail

### 1940s–1950s: Foundations

**1943** — McCulloch & Pitts publish "A Logical Calculus of Ideas Immanent in Nervous Activity." First mathematical model of a neuron as a threshold logic unit. No learning yet — weights are set by hand.

**1950** — Alan Turing publishes "Computing Machinery and Intelligence." Proposes the imitation game (Turing Test) as a proxy for machine intelligence. Frames AI as an engineering problem: build a child machine, then educate it.

**1956** — Dartmouth Summer Research Project. John McCarthy coins "Artificial Intelligence." Attendees include Minsky, Shannon, Newell, Simon. The field names itself and sets its initial agenda: logic, search, symbolic reasoning.

**1957** — Frank Rosenblatt builds the Mark I Perceptron at Cornell. First hardware implementation of a learning algorithm. Learns to classify simple patterns; media coverage is breathless and overblown.

**1958** — McCarthy develops Lisp, the dominant AI language for the next three decades.

### 1960s: Early Optimism

Rule-based systems, search algorithms, and natural language demos (ELIZA, 1966) generate excitement. Newell and Simon's General Problem Solver (1957) promises general reasoning. Progress is real but narrow — systems are brittle outside their training domain.

**1969** — Minsky & Papert publish *Perceptrons*. Proves single-layer perceptrons cannot learn XOR (a linearly inseparable function). Widely (and somewhat unfairly) blamed for killing neural network research for a decade, though multi-layer solutions were already known in principle.

### 1970s–1980s: First AI Winter

**1973** — Lighthill Report (UK). Concludes AI research has failed to live up to its promises; recommends defunding most areas. UK research largely collapses.

**1974–1980** — First AI Winter. US and UK funding agencies cut grants. Neural network research nearly dies. Symbolic AI survives — expert systems emerge as the practical alternative.

**1980s: Expert Systems Boom**

MYCIN, XCON, and hundreds of commercial expert systems encode domain knowledge as rule bases. Corporations spend billions. Lisp machines (specialized hardware) are sold. The business case seems validated.

**1986** — Rumelhart, Hinton, and Williams publish "Learning Representations by Back-propagating Errors" in *Nature*. Backpropagation is not new (Werbos, 1974; Linnainmaa, 1970) but this paper makes it practical and popularizes it. Multi-layer networks can learn — the Minsky/Papert critique is answered.

**1986** — Hinton introduces distributed representations (vs. symbolic local representations). Seeds the idea that meaning emerges from patterns across many units, not single symbols.

### 1987–1993: Second AI Winter

Expert systems prove expensive to maintain, cannot handle uncertainty or learn from data, and fail to scale. The Lisp machine market collapses in 1987. AI companies fold. A second funding drought follows.

**1989** — LeCun et al. demonstrate convolutional neural networks (LeNet) on handwritten digit recognition. Works, but hardware is too slow for larger problems. Filed away for two decades.

**1991** — Hochreiter identifies the vanishing gradient problem: in deep networks, gradients shrink exponentially through layers, making learning in early layers nearly impossible. No good solution yet.

### 1990s: Machine Learning Renaissance

AI rebrands. Researchers stop trying to build general intelligence and focus on well-defined statistical problems. The word "machine learning" replaces "AI" in many academic papers.

**1995** — Cortes & Vapnik publish Support Vector Machines. SVMs dominate classification benchmarks through the 2000s. Theoretically principled, effective on small-to-medium data with hand-crafted features.

**1997** — Hochreiter & Schmidhuber publish Long Short-Term Memory (LSTM). Gating mechanisms solve the vanishing gradient problem for recurrent nets. Becomes the standard for sequence modeling for two decades.

**1997** — Deep Blue defeats Garry Kasparov at chess. Search + evaluation function, not learning. Symbolic milestone; neural networks irrelevant here.

**1998** — LeCun et al. deploy LeNet-5 commercially for check reading at US banks. First real production neural network at scale.

### 2000s: Data and Infrastructure Build-Up

The internet generates massive labeled data. GPUs begin to be used for non-graphics compute. The pieces are assembling.

**2003** — Bengio et al., "A Neural Probabilistic Language Model." First neural language model. Learns word embeddings as a side effect. Sets the stage for distributed word representations.

**2006** — Hinton & Salakhutdinov, "Reducing the Dimensionality of Data with Neural Networks" (*Science*). Introduces Deep Belief Networks; demonstrates that deep architectures can be pre-trained layer by layer with RBMs, then fine-tuned. Relaunches neural network research. Hinton coins "deep learning."

**2009** — Fei-Fei Li and colleagues release ImageNet: 14M labeled images, 1000 categories. Sets up the benchmark that will define the next era.

### 2010s: Deep Learning Takeover

**2012** — AlexNet (Krizhevsky, Sutskever, Hinton). Wins ImageNet by a 10.9% margin over the next best entry (top-5 error: 15.3% vs 26.2%). Uses ReLU activations, dropout, data augmentation, two GTX 580 GPUs. The discontinuity is so large that the community cannot ignore it. This is the moment the modern era begins.

**2013** — Mikolov et al. (Google), Word2Vec. Dense word embeddings via skip-gram and CBOW training. "king − man + woman ≈ queen" popularizes vector arithmetic on meaning. Transfer learning for NLP becomes conceivable.

**2014** — Bahdanau et al., "Neural Machine Translation by Jointly Learning to Align and Translate." Introduces the attention mechanism for seq2seq models. Allows decoder to selectively attend to encoder states. Precursor to self-attention.

**2014** — Goodfellow et al., Generative Adversarial Networks (GANs). Generator vs. discriminator game produces realistic images. Opens a new research direction for generative modeling.

**2015** — He et al., ResNets (Deep Residual Learning). Residual / skip connections solve vanishing gradients for very deep networks (100–1000 layers). Wins ImageNet 2015 with 152 layers.

**2015** — Baidu's DeepSpeech and Google's speech recognition reach human-level accuracy on certain benchmarks. First "superhuman" claims in perception tasks.

**2016** — DeepMind's AlphaGo defeats Lee Sedol 4–1. Go was considered AI-hard due to its search space (~10^170 states). Uses deep RL + MCTS. Shifts the AI narrative from "pattern matching" to "strategic reasoning."

**2017** — Vaswani et al., "Attention Is All You Need" ([[vaswani-attention-2017]]). The Transformer: eliminates recurrence, uses only self-attention. Parallelizable, scalable. Becomes the universal architecture within 3 years. See [[Transformer Architecture]].

**2018** — BERT (Devlin et al., Google). Bidirectional Transformer encoder pre-trained on masked language modeling. Fine-tuning BERT on any NLP task immediately beats prior state of the art. Transfer learning paradigm fully established in NLP.

**2018** — GPT-1 (OpenAI). Unidirectional (decoder-only) Transformer pre-trained on BooksCorpus. Shows that causal language modeling + fine-tuning is a viable alternative to BERT's masked approach.

**2019** — GPT-2 (OpenAI, 1.5B parameters). Generates fluent long-form text. OpenAI controversially stages its release over concern about misuse. In retrospect, the concern was premature, but it established the precedent of responsible release practices.

### 2020s: Foundation Models and Scale

**2020** — Kaplan et al. (OpenAI), scaling laws paper ([[kaplan-scaling-laws-2020]]). Power-law relationships between loss, parameters N, data D, and compute C. Established that larger models trained on more data are reliably better. Justified the scaling bet.

**2020** — GPT-3 (OpenAI, 175B). Few-shot learning: the model performs tasks from examples in the prompt, no gradient updates. "In-context learning" emerges as a new capability. The API launches; the era of LLM-as-service begins.

**2021** — GitHub Copilot (powered by Codex, OpenAI). First mainstream LLM-powered product with millions of users. Demonstrates real economic value.

**2021** — CLIP (OpenAI). Contrastive language-image pre-training. Zero-shot image classification. Opens multimodal research.

**2022** — Hoffmann et al. (DeepMind), Chinchilla ([[hoffmann-chinchilla-2022]]). Revised scaling laws: prior models (including GPT-3) were compute-optimal at ~1–2 tokens/param but are inference-suboptimal. The revised rule: ~20 tokens/param. Chinchilla 70B (1.4T tokens) beats Gopher 280B (300B tokens). Shifts industry toward "overtrained" smaller models.

**2022** — Ouyang et al. (OpenAI), InstructGPT ([[ouyang-instructgpt-2022]]). RLHF at scale. A 1.3B InstructGPT beats 175B GPT-3 on human preference. Demonstrates that alignment transforms capability. Establishes the SFT → RM → PPO pipeline as the industry standard.

**2022** — Stable Diffusion (Stability AI, open weights). Latent diffusion for text-to-image. First open model that matches or exceeds closed alternatives. Triggers an explosion of generative image applications.

**November 2022** — ChatGPT launches. Reaches 100M users in 2 months (fastest product growth in history at the time). AI becomes a mass consumer product. The public narrative shifts permanently.

**2023** — GPT-4 (OpenAI). Multimodal (image + text inputs). Passes bar exam at ~90th percentile. Passes many professional certification exams. Scores that would have required genuine domain expertise now produced by a model.

**2023** — Llama (Meta) and Llama 2. Open-weight models at GPT-3 quality. The open-source ecosystem explodes: fine-tuning, quantization, local deployment. See [[Llama Family]].

**2023** — Mixtral 8x7B (Mistral). Open-weight MoE; beats Llama 2 70B while using 12.8B active parameters. Demonstrates MoE viability in open source. See [[Mixtral 8x7B]].

**2023** — Claude 2 (Anthropic). 100K context window. Constitutional AI applied at scale.

**2024** — DeepSeek-V3 (~$5.6M training cost). High-efficiency MoE; competitive with GPT-4 at fraction of cost. Signals that the "only big labs can train frontier models" assumption is breaking down. See [[DeepSeek-V3]].

**2024–2025** — Reasoning models emerge (OpenAI o1, o3; DeepSeek-R1). Chain-of-thought as extended internal computation, not just prompting. Separate inference-time scaling from training-time scaling.

**2025** — GPT-OSS 120B (OpenAI). First open-weight frontier-class MoE from OpenAI; Apache 2.0 license. See [[GPT-OSS 120B]].

## Connections

- [[Transformer Architecture]] — The 2017 architectural shift that defines the current era.
- [[Scaling Laws]] — The mathematical framework (2020, 2022) that explains why the 2020s scaling push worked.
- [[RLHF]] — Alignment technique (2022) that converted capable but unruly LLMs into useful products.
- [[AI Winters]] — Detailed page on the two funding collapses and why they happened.
- [[Deep Learning Revolution]] — The 2012–2017 period in depth: AlexNet through Transformer.
- [[Transformer Era]] — The 2017–present period: BERT, GPT, scaling, ChatGPT moment.
- [[Attention Mechanism]] — The mechanism at the heart of the 2014–2017 transition.
- [[Mixture of Experts]] — Architecture that became dominant in the 2023–2025 efficiency push.

## Open Questions

- Was the 2022 ChatGPT moment a genuine phase transition or just a UX/marketing change applied to capabilities that had existed for a year?
- Will reasoning models (o1/R1 style) constitute a third distinct era, or are they an extension of the scaling paradigm?
- The "two winters" story is a bit of a myth — there were always active researchers. How much did the winters actually slow things down vs. just redirecting effort?
- Is the current pace of progress sustainable, or are we approaching a "third winter" as easy gains saturate?

## Sources

- vaswani-attention-2017
- kaplan-scaling-laws-2020
- hoffmann-chinchilla-2022
- ouyang-instructgpt-2022
- (many events here are widely documented public record; primary sources needed for each claim in a future ingest pass)
