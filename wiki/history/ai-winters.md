---
title: "AI Winters"
type: history
tags: [history, ai-winter, funding, symbolic-ai, expert-systems, perceptrons]
created: 2026-04-07
updated: 2026-04-07
sources: []
related: [[AI History Timeline]], [[Deep Learning Revolution]], [[Transformer Era]]
status: draft
---

## Summary

Two major "AI winters" — periods of sharply reduced funding and research interest — punctuated the field's history: the first roughly 1974–1980, the second 1987–1993. Both followed the same pattern: a period of confident overpromising, a credibility crisis when deliverables failed to materialize, then dramatic defunding. Neither killed AI research permanently; each winter redirected the field. The second winter is directly responsible for the long incubation of deep learning — the researchers who survived it (Hinton, LeCun, Bengio) became the architects of the 2012 revolution.

## First AI Winter (1974–1980)

### Causes

**The ALPAC Report (1966):** The Automatic Language Processing Advisory Committee found that machine translation systems were twice as expensive, twice as slow, and half as accurate as human translators. Recommended defunding of MT research. The first major credibility collapse — AI had been oversold to funders as a near-term translation technology.

**Minsky and Papert — Perceptrons (1969):** Minsky and Papert's book mathematically proved that single-layer perceptrons cannot learn XOR (or any non-linearly-separable function). Widely interpreted (somewhat incorrectly) as showing fundamental limits of neural networks. Triggered a flight from connectionist research toward symbolic AI. In retrospect: they were right about single-layer perceptrons, not about neural networks in general — multi-layer networks had already been conceived but were not yet practical.

**The Lighthill Report (1973):** James Lighthill's UK government report on AI progress was scathing. He concluded that AI had failed to live up to its promises in robotics, language processing, and general problem-solving, and that "combinatorial explosion" (exponential growth in problem complexity) made many ambitious AI goals fundamentally intractable. The report led to near-complete defunding of AI in the UK.

**DARPA retrenchment (1974):** Following the Lighthill-style analysis, DARPA cut funding for academic AI, particularly speech recognition and general problem-solving systems.

### Effects

- Neural network research essentially ceased in academia for ~10 years
- Symbolic AI (logic-based, rule-based systems) remained funded as the "sensible" approach
- A generation of graduate students avoided AI as a research area
- Most funding shifted to specific applied problems rather than general AI

### How It Ended

The winter thawed gradually through the early 1980s as expert systems demonstrated real commercial value (XCON, MYCIN, R1) and as DARPA funded the Strategic Computing Initiative (1983). Interest in neural networks revived with Hopfield Networks (1982) and the rediscovery of backpropagation (Rumelhart, Hinton, Williams, 1986).

## Second AI Winter (1987–1993)

### Causes

**Expert systems bust:** The 1980s boom in expert systems (knowledge-based rule systems like XCON, used in manufacturing) collapsed. Expert systems required expensive domain experts to hand-code rules; they were brittle (failed outside their training domain); maintenance costs scaled superlinearly. The AI application that had attracted hundreds of millions in venture capital simply didn't work at scale. Companies that had invested heavily (including General Motors, DEC) abandoned their AI programs.

**LISP machine market collapse (1987):** A specialized hardware sector had grown to build computers optimized for LISP (the dominant AI programming language). When general-purpose workstations (Sun, Apollo) became powerful enough to run LISP software more cheaply, the LISP machine market collapsed almost overnight. Companies like Symbolics, LMI, and Thinking Machines wrote down billions in losses.

**DARPA's SCI cancellation:** The Strategic Computing Initiative, which had funded ambitious military AI applications (autonomous vehicles, battle management systems), was progressively defunded after the projects failed to deliver. By 1987, DARPA had concluded that the promised capabilities were not achievable on the advertised timescale.

**Connectionionist skepticism:** Despite Rumelhart et al.'s 1986 backpropagation paper, neural networks were still seen as computationally intractable for large tasks. Training on meaningful datasets required compute that didn't exist yet.

### Effects

- Venture capital fled AI almost entirely
- "Artificial intelligence" became a term companies avoided (preferring "machine learning," "expert systems," "knowledge engineering")
- Japan's Fifth Generation Computer Project, which had invested heavily in AI hardware and software, ended in failure (1992)
- Academic AI programs contracted; many pivoted to subfields like NLP, computer vision, or planning that could show incremental progress

### Survivors

The researchers who maintained neural network research through the second winter are now called the **"deep learning triumvirate"**:
- **Geoffrey Hinton** — continued working on Boltzmann machines, then recurrent networks, then CNNs; eventually Capsule Networks and deep learning theory at University of Toronto (and Google)
- **Yann LeCun** — developed convolutional neural networks (LeNet, 1989); worked at Bell Labs and later NYU; persisted with practical vision applications
- **Yoshua Bengio** — worked on language modeling and sequence models at Université de Montréal; later focus on representation learning

All three received the Turing Award in 2018 "for conceptual and engineering breakthroughs that have made deep neural networks a critical component of computing."

### How It Ended

The second winter ended gradually through the late 1990s and 2000s, driven by:
- **Moore's Law**: compute finally caught up to what neural networks needed
- **The internet**: massive labeled datasets became available for the first time
- **Incremental wins**: speech recognition (Hidden Markov Models + neural features), spam detection, recommendation systems
- **ImageNet (2009)**: created a standard million-image benchmark that exposed how bad existing computer vision methods were — and made the target clear for deep networks

The formal end of the second winter is typically marked by **AlexNet (2012)**: Krizhevsky, Sutskever, and Hinton's GPU-trained CNN that won ImageNet by a 10.8 percentage point margin, triggering the [[Deep Learning Revolution]].

## Lessons and Recurring Pattern

Both winters followed the same cycle:
1. **Overpromising**: researchers and funders claim near-term transformative results
2. **Plateau**: progress slows as fundamental obstacles (data, compute, architecture) aren't yet solved
3. **Credibility collapse**: promised deliverables don't arrive; high-profile failures become public
4. **Defunding**: government and private capital retreats en masse
5. **Redirection**: the field reorganizes around more tractable subproblems; some researchers keep working

The winters were not wrong in their criticisms — the systems *were* overextended relative to the capabilities of the time. The error was treating temporary technical limitations as fundamental impossibilities.

**The counter-narrative**: The second winter arguably made deep learning *better*. Hinton, LeCun, and Bengio had 15 years to refine their ideas without hype pressure or venture capital expectations. When compute finally arrived in 2012, they had unusually clean, mature architectures ready to scale.

## Could a Third Winter Occur?

Active debate in the field as of 2025. Potential triggers:
- A major AI safety incident eroding public trust
- A genuine capability plateau as scaling laws run into compute or data limits
- Economic downturn reducing inference and training investment
- Regulatory interventions following from EU AI Act, US executive orders, etc.

The current wave is qualitatively different from the previous two: there are now trillion-dollar commercial deployments (GitHub Copilot, ChatGPT, Claude), making abrupt defunding economically implausible. However, a "credibility collapse" narrative — driven by AI not meeting specific productivity promises — remains possible.

## Connections

- [[AI History Timeline]] — both winters appear in the full chronology
- [[Deep Learning Revolution]] — the 2012 explosion that ended the second winter
- [[Transformer Era]] — the subsequent era that built on deep learning's foundations

## Sources

_(No primary sources ingested yet. Key references: Lighthill 1973 report, ALPAC 1966 report, Minsky and Papert "Perceptrons" 1969, Dreyfus "What Computers Can't Do" 1972. These are historical documents rather than machine learning papers.)_
