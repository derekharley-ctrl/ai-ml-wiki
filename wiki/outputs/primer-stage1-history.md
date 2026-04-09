---
title: "Primer: Stage 1 — History and Context"
type: output
tags: [primer, beginner, learning-path]
created: 2026-04-07
updated: 2026-04-07
sources: []
related: [[AI History Timeline]], [[AI Winters]], [[Deep Learning Revolution]], [[Transformer Era]]
status: current
---

## Summary

AI has been a serious scientific pursuit since the 1950s. It almost died twice — both times because researchers hit a wall that the dominant approach of the day couldn't scale past. Understanding *why* those approaches failed, and what eventually replaced them, is the single best preparation for reading technical AI content. This page tells that story.

---

## Start Here: The Shape of the Story

Before any equations or architectures, here is the shape of AI history in one paragraph.

Researchers have been trying to make machines think since the 1950s. For the first few decades, they tried to teach machines by writing rules: "if you see this, do that." It worked in narrow cases and then broke down completely. The field crashed twice, losing funding and credibility. A small, stubborn minority kept working on a completely different approach: instead of writing rules, could you show a machine enough examples that it *learned* the rules itself? In 2012, that approach suddenly worked dramatically better than anything that had come before. Then, in 2017, a single new design — the transformer — changed the trajectory of everything. By 2022, systems built on transformers were having fluid conversations, writing code, and passing professional exams. And this is still the very early stages.

That's the arc. Now for the texture.

---

## The First Era (1950s–1960s): Everything Seems Possible

The field of artificial intelligence was officially born in 1956 at a workshop at Dartmouth College, where a small group of mathematicians and scientists gathered and collectively agreed that building a thinking machine was a solvable problem.

The optimism was spectacular and, in retrospect, touching. Marvin Minsky, one of the founding figures of the field, predicted in 1970 that "within a generation... the problem of creating 'artificial intelligence' will be substantially solved." Herbert Simon, another pioneer, predicted in 1965 that "machines will be capable, within twenty years, of doing any work a man can do."

They weren't being reckless. The early results were genuinely impressive. Researchers built programs that could:

- Play chess better than most amateur human players
- Solve algebra problems stated in plain English
- Prove mathematical theorems
- Demonstrate basic common-sense reasoning in toy environments

These were real achievements. The programs worked by **encoding rules explicitly** — human experts sat down and wrote out every piece of knowledge the program would need, as a giant chain of "if this, then that" statements. It was called **symbolic AI** or rule-based AI.

The problem with rules is brittleness. A rule-based chess program knows exactly what to do in the situations its creators anticipated. The moment a situation arises that wasn't anticipated — a slightly unusual board position, an opponent who plays unconventionally — the system either fails entirely or makes a nonsensical move. The world is not a tidy rulebook. It is an endless cascade of situations no one has anticipated in advance.

---

## The First Winter (1974–1980): The Rules Hit a Wall

By the early 1970s, the gap between the promise and the delivery was impossible to ignore.

The US and UK governments had been funding AI research generously throughout the 1960s, mostly for military and strategic applications. In 1973, a British report called the Lighthill Report delivered a withering assessment: AI research had produced no systems of "general" intelligence, and the rule-based approach had fundamental limitations that couldn't be overcome by more clever rules or faster computers.

Funding collapsed. Major programs were cancelled. A generation of researchers left the field.

The technical diagnosis was correct, even if the implications were overstated. The rules-based approach had a ceiling. No matter how many rules you wrote, you were always one unanticipated situation away from failure. And the real world is *composed* of unanticipated situations.

The lesson, in retrospect: **intelligence is not enumerable**. You cannot list out all the rules that constitute human judgment, because human judgment doesn't work by following a list. It works by recognising patterns across enormous amounts of experience. You cannot hard-code experience.

---

## The Second Era (1980s): Smarter Rules Don't Fix the Problem

The field didn't die entirely. By the early 1980s, a new approach emerged: **expert systems**.

Instead of writing rules for general reasoning, researchers focused on specific, narrow domains. A medical expert system might contain thousands of rules encoding the diagnostic knowledge of experienced physicians: "If the patient has fever AND elevated white blood cell count AND localised abdominal pain, THEN consider appendicitis." A configuration expert system might encode the rules for assembling a complex computer order — Digital Equipment Corporation built one called XCON that was genuinely saving the company millions of dollars a year by the mid-1980s.

Expert systems were a genuine commercial success. Companies sprang up to sell them. The AI market grew to over a billion dollars annually. The field had reinvented itself and found a real use case.

But the same brittleness was still there, hiding under the surface.

Expert systems were expensive to build — you needed domain experts to sit with knowledge engineers for months, explaining their reasoning so it could be encoded as rules. They were expensive to maintain — every time the world changed (new treatments, new products, new regulations), someone had to manually update the rule database. And they still couldn't handle situations outside their explicit knowledge base. The XCON system, impressive as it was, had no ability to handle a customer request it hadn't been specifically programmed for.

Worse, as companies tried to expand expert systems beyond narrow domains, the rule bases became enormous and contradictory. Maintaining thousands of interacting rules, making sure they didn't conflict with each other, became a project in itself.

---

## The Second Winter (1987–1993): The Market Crashes

By 1987, the specialised hardware that expert systems ran on had been overtaken by cheaper general-purpose workstations. The business case collapsed overnight. Companies that had sold AI hardware and software went bankrupt. DARPA, the US military research agency, dramatically cut AI funding.

The second AI winter arrived.

But this time, something different was happening underground.

A small number of researchers — largely ignored by the mainstream, working without much funding or recognition — had been quietly developing an entirely different approach. They were trying to build systems that learned from examples rather than rules. They called these systems **neural networks**, and by the late 1980s and early 1990s, they were producing their first genuinely promising results.

The details are in [[AI Winters]], which covers both crashes in depth. The important point here is the contrast: while the rules-based mainstream was collapsing, the learning-based underground was preparing something different.

---

## The Key Insight: Learning From Data

The idea behind neural networks is disarmingly simple.

Instead of writing rules, what if you showed a program thousands of examples — labelled photos, labelled sentences, labelled medical records — and let it figure out the patterns on its own? Instead of encoding "a cat has pointy ears and whiskers," what if you showed it 100,000 labelled photos of cats and let it discover for itself what cats tend to look like?

This is called **learning from data**, and it is the foundation of everything modern AI does.

A neural network is a mathematical structure loosely inspired by the brain — layers of interconnected nodes, each doing a small computation, passing results to the next layer. At first, the network knows nothing: its internal numbers (called "weights") are set randomly. When you show it a labelled example and ask it to make a prediction, it almost certainly gets it wrong. But then you calculate *how wrong* it was and adjust the weights slightly in the direction that would have made it less wrong. Do this millions of times, across millions of examples, and the weights gradually settle into values that let the network make good predictions on data it has never seen before.

The network isn't following rules. It has built up a kind of compressed representation of the patterns in its training data. Those patterns live in the weights — billions of numbers that encode something like knowledge, though in a form we can't read directly.

This is fundamentally different from the rule-based approach. It scales. The more data you give it, the better it gets. The more computation you throw at it, the more complex the patterns it can represent. You don't need to anticipate every situation in advance — the network has seen enough situations that it can interpolate sensibly when something new comes along.

The problem, through the 1990s and 2000s, was that it *worked in principle* but not yet in practice at the scale needed to be useful. Neural networks were slow to train and produced mediocre results on hard problems. The field kept making incremental progress, but the breakthroughs felt always just out of reach.

---

## The Deep Learning Revolution (2012)

On September 30, 2012, at an image recognition competition in Florence, Italy, something happened that shocked the field.

The competition was called ImageNet, and it had been running since 2010. Contestants were given over a million labelled photographs — dogs, cats, planes, guitars, faces, furniture, street scenes — and had to train a program to correctly label images it had never seen. The best approaches, up to that point, had achieved error rates of around 26%.

A team from the University of Toronto, led by Geoffrey Hinton with his students Alex Krizhevsky and Ilya Sutskever, submitted a system called **AlexNet**. It used a neural network approach that had been largely dismissed or ignored for the previous decade.

AlexNet's error rate: 15.3%.

The second-place team: 26.2%.

AlexNet didn't beat the competition. It *demolished* it. The margin — roughly 10 percentage points, when the best previous improvement year-on-year had been a fraction of that — was so large that it didn't look like a better solution to the same problem. It looked like a different category of thing entirely.

The field immediately understood what had happened. Several ingredients had converged simultaneously:

**More data.** ImageNet had assembled over a million labelled images — a training dataset vastly larger than anything used before. Neural networks, which learn from examples, finally had enough examples to learn from.

**More compute.** AlexNet ran on graphics processing units (GPUs) — hardware designed for video games that turned out to be remarkably well-suited to the matrix multiplications that neural networks require. Suddenly, training times dropped from months to days.

**Deeper networks.** AlexNet used eight layers, far more than most previous attempts. Deeper networks can represent far more complex patterns. The key technique that made deep networks trainable — making sure the learning signal didn't vanish before it reached the early layers — had been worked out in the years prior.

The term "deep learning" — learning with many-layered (deep) networks — became the new name for this approach, and the years 2012–2017 were its golden age of growth.

The full story of this period is in [[Deep Learning Revolution]].

---

## The Transformer (2017): The Architecture That Changed Everything

By 2017, deep learning had conquered image recognition, speech recognition, and many other tasks. But language — reading and writing text — was still relatively difficult.

The dominant approach to language was **recurrent neural networks (RNNs)**, which processed text word by word, left to right, like reading a sentence one word at a time and updating a running "memory" as you go. This worked tolerably but had serious problems: the memory faded over long passages, and the word-by-word processing was slow because each step depended on the previous one.

In June 2017, eight researchers at Google Brain published a paper with a deliberately provocative title: **"Attention Is All You Need."** They proposed a completely new architecture for processing language: the **transformer**.

The key innovation was to discard the word-by-word approach entirely. Instead of reading text sequentially, the transformer processes the entire sequence at once — every word pays "attention" to every other word simultaneously. A word doesn't just update a running memory; it directly queries all other words and asks "how relevant are you to my meaning right now?"

This "attention mechanism" solved the fading memory problem (because every word has direct access to every other word, not just its neighbors) and was dramatically faster to train (because the computation could be parallelised across the whole sequence instead of running one step at a time).

The results were immediately superior to all previous approaches on language tasks. Within months, the whole field had switched over.

And then something unexpected happened. Researchers discovered that the transformer could be scaled up — given more layers, more parameters, trained on more data — and it kept getting better. Not just a little better. Dramatically better. Systems trained on text alone, without any specific task programming, developed the ability to write coherent paragraphs, answer questions, translate languages, summarise documents, and generate code — just from learning to predict what word comes next in a sentence.

The full story of what happened next is in [[Transformer Era]]: BERT, GPT, the scaling laws, the ChatGPT moment, the emergence of reasoning capabilities, and the current state of the field.

---

## Why Read the History Before the Technical Pages

The history pages in this wiki are the best entry point for a new reader — not because they're easier (though they mostly are), but because they answer the question that makes technical material make sense: **why was this invented?**

The attention mechanism in transformers was invented because recurrent networks had a specific, measurable flaw. Understanding that flaw makes the solution feel obvious in retrospect. Without the context, the attention mechanism is just a clever piece of math with no clear motivation.

Similarly: RLHF (training language models using human feedback) was invented because large language models trained only to predict text would produce outputs that were technically fluent but unreliable or harmful. Knowing the problem makes the technique legible.

History is not just background. In a field as fast-moving as AI, understanding *why* something was built is often the only way to understand *what* it actually does.

**Recommended reading order for history pages:**

1. [[AI History Timeline]] — The full chronology, 1943 to present. Read the entries up to 2012 first to anchor the story.
2. [[AI Winters]] — The two crashes in depth. This explains the sociology of the field as much as the science.
3. [[Deep Learning Revolution]] — 2012–2017. The period when neural networks became the dominant paradigm.
4. [[Transformer Era]] — 2017–present. The current paradigm, still unfolding.

After those four pages, the technical concepts in this wiki — [[Transformer Architecture]], [[Attention Mechanism]], [[Scaling Laws]], [[RLHF]] — will be far more accessible than if you encountered them cold.

---

## Before Moving On, You Should Understand...

Work through this checklist before moving to Stage 2 (Transformer Architecture) or the deeper technical pages.

- [ ] You can explain the rule-based (symbolic AI) approach in plain English, including its core limitation: brittleness in unanticipated situations.
- [ ] You know why the first AI winter happened (late 1970s): the rules-based approach hit a ceiling, and funding collapsed when that ceiling became undeniable.
- [ ] You can describe what expert systems were and why they represented an improvement over general symbolic AI — and why they still failed the same way.
- [ ] You know why the second AI winter happened (late 1980s): expert system hardware was displaced and the maintenance costs became unsustainable.
- [ ] You can explain the core insight of the learning-from-data approach: instead of coding rules, you train a network on examples and let it figure out the patterns itself.
- [ ] You know what made 2012 (AlexNet) a turning point: more data (ImageNet), more compute (GPUs), and deeper networks converging simultaneously.
- [ ] You can describe in one sentence why RNNs struggled with long text, and what the transformer's key innovation was (processing the whole sequence at once via attention).
- [ ] You understand why transformers scaled unexpectedly — that training on more data with more parameters kept producing qualitative improvements, not just incremental ones.
- [ ] You have read (or plan to read) [[AI History Timeline]], [[AI Winters]], [[Deep Learning Revolution]], and [[Transformer Era]] in the wiki.
