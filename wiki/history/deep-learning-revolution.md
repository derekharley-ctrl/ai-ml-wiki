---
title: "Deep Learning Revolution"
type: history
tags: [history, deep-learning, imagenet, alexnet, convnets, word2vec]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017]
related: [[AI History Timeline]], [[Transformer Era]], [[Attention Mechanism]], [[Transformer Architecture]]
status: stub
---

## Summary

The deep learning revolution spans roughly 2012–2017: from AlexNet's ImageNet win to the publication of the Transformer. It is characterised by the transition from hand-crafted features + shallow classifiers to end-to-end learned representations. The key enablers were GPUs (raw compute), ReLU activations (training stability), dropout (regularization), and large labeled datasets (ImageNet, Common Crawl).

## Key Points

- AlexNet (2012) is the inflection point: a 10.9 percentage-point margin over the next best entry at ImageNet was too large to attribute to luck.
- CNNs went from curiosity (LeCun 1989, 1998) to dominant paradigm in one year (2012).
- Word2Vec (2013) did for NLP what ImageNet did for vision: showed that unsupervised pre-training + transfer works.
- Attention (Bahdanau, 2014) was initially a fix for seq2seq length bottleneck; its deeper significance (attention as general mechanism) was not immediately apparent.
- ResNets (2015) solved vanishing gradients at depth; effectively removed architecture as a bottleneck, enabling arbitrarily deep models.
- GANs (2014) opened generative modeling as a research direction.
- The revolution was GPU-driven: NVIDIA's GTX 580 (2010) was the hardware catalyst.

## Open Questions

- Was 2012 truly discontinuous, or had the components been ready for 2–3 years with only GPU access missing?
- Why did attention emerge in seq2seq (NLP) before it spread to vision? Was it purely task-driven?

## Sources

_(Primary sources to ingest: Krizhevsky et al. 2012 AlexNet, Mikolov et al. 2013 Word2Vec, Bahdanau et al. 2014 attention, He et al. 2015 ResNets, Goodfellow et al. 2014 GANs.)_
