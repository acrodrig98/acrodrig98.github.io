---
layout: default
title: "AI Research Experiment: Humans bend, LLMs snap: how people and language models read through typos"
date: 2026-12-07
categories: general
---

# AI Research Experiment: Humans bend, LLMs snap: how people and language models read through typos

*Paper · five LLMs + 16 people · [OpenReview](https://openreview.net/forum?id=wqhTdA4m3J) · [code and data](https://github.com/acrodrig98/llm-spelling)*

## Summary

- We gave five LLMs and 16 people the same 50 easy arithmetic questions written out in words (*"five times three"*), then scrambled letters at random. Each letter was swapped for a random one with probability ε, from 0 (clean) to 0.45 (nearly half the letters wrong).
- Every subject, human or model, gets 100% on clean text, and every accuracy curve falls off like an S-shaped (logistic) curve as ε grows. We summarize each curve with two numbers: **ε₅₀**, the corruption level where accuracy hits 50%, and **k**, how steep the drop is.
- **Same breaking point.** The best models match people on *where* they fail: ε₅₀ ≈ 0.26 for GPT-4o and Mercury-2 vs 0.245 for humans, within error bars.
- **Different way of breaking.** Every model fails more *abruptly* than people do. Humans have |k| = 9.2; the five models range from 10.4 to 14.6, about 1.5× steeper. People degrade gradually across a wide range of noise; models hold up and then collapse.
- **Size isn't the lever.** Llama-3.3-70B, the largest model we tested, breaks earlier (ε₅₀ = 0.19) than GPT-4o-mini (0.22). The evidence points instead at the tokenizer: once letters are corrupted, words shatter into sub-word fragments, and models differ in how much fragmentation they can absorb.

The takeaway: a single robustness number ("accuracy at 10% typos") hides the most telling part of the curve. Two systems can share a breaking point and still fail in very different ways.

## Why this matters

Real inputs are messy: typos, OCR errors, speech-to-text mistakes, adversarial misspellings. Earlier work showed that character noise breaks neural translation systems (Belinkov & Bisk, 2018), and psychologists have long studied how people read words with jumbled letters (Rayner et al., 2006). Most robustness benchmarks test one or two noise levels. We traced the **whole curve**, from clean text to near-gibberish, and put people on exactly the same task so the comparison is direct.

The question was simple: when humans and LLMs fail at reading corrupted text, do they fail the same way?

## Setup

**The task.** 50 arithmetic questions written in English words, 10 each of addition, subtraction, multiplication, division, and "mixed" (squaring, halving, *"a gross divided by twelve"*). Answers are integers from 0 to 100. The arithmetic is deliberately trivial, so a wrong answer means the subject failed to *read* the question, not to compute it.

**The noise.** Each letter is independently replaced by a random different letter with probability ε. Spaces stay put. Here's one question at increasing noise:

| ε | What the subject sees |
|---|---|
| 0 | five times three |
| 0.10 | eive times three |
| 0.20 | pivc timez threw |
| 0.35 | fmvn awmes dhree |
| 0.45 | fije cimas ztree |

We used 19 evenly spaced values of ε from 0 to 0.45, with a fresh random corruption at every level.

**The models.** Five LLMs spanning three architectures and several vendors:

| Model | Architecture |
|---|---|
| GPT-4o, GPT-4o-mini | Autoregressive Transformer (OpenAI) |
| Llama-3.3-70B | Autoregressive Transformer (Meta) |
| Jamba-Mini | Hybrid Transformer–Mamba (AI21) |
| Mercury-2 | Diffusion language model (Inception) |

Each model saw all 50 corrupted questions in one prompt and returned a JSON list of answers, at temperature 0, with 11 random corruption draws per noise level.

**The people.** 16 participants answered the same corrupted questions in a web app we built for the study, one question per noise level, typing an integer answer.

**The fit.** For each subject we fit accuracy vs. ε with a logistic curve, f(ε) = 1 / (1 + exp(−k(ε − ε₅₀))), and report 95% confidence intervals.

## Results

![Figure 1](/assets/llm-spelling-fig1.png)

*Figure 1. Accuracy vs. character corruption rate for five LLMs and 16 people. Error bars are one standard deviation; the human bars are wide because each person answered one question per noise level.*

### 1. The best models match people on where they break

| Subject | ε₅₀ (50% accuracy) | k (steepness) |
|---|---|---|
| Mercury-2 | 0.268 ± 0.011 | −14.6 ± 2.1 |
| GPT-4o | 0.261 ± 0.012 | −12.6 ± 1.9 |
| **Humans (n=16)** | **0.245 ± 0.017** | **−9.2 ± 1.6** |
| GPT-4o-mini | 0.223 ± 0.006 | −14.2 ± 1.2 |
| Llama-3.3-70B | 0.191 ± 0.005 | −13.5 ± 0.9 |
| Jamba-Mini | 0.157 ± 0.019 | −10.4 ± 2.2 |

GPT-4o, Mercury-2 and people all reach 50% accuracy when about a quarter of the letters are wrong. By this measure alone, the strongest models read corrupted text as well as people do.

### 2. But every model snaps where people bend

![Figure 2](/assets/llm-spelling-fig2.png)

*Figure 2. Steepness |k| for each subject with 95% confidence intervals. People have the gentlest slope of anyone tested.*

The slope tells a different story. The human interval for k excludes the point estimates of four of the five models (all but Jamba-Mini). In concrete terms, people go from 75% to 25% accuracy over a noise range about 0.24 wide; GPT-4o-mini covers the same drop in about 0.15. Models stay near-perfect for longer, then fall off a cliff.

The *kind* of mistake differs too. When people get it wrong, they are more often close: about 16% of human errors are within ±1 of the right answer, against 4–11% for the models. Only about a quarter of human errors are off by an order of magnitude or more, against nearly 40% for GPT-4o and Mercury-2. Human reading fails partially and gives approximate answers; model reading tends to either work or produce something far off.

The gap holds within every operation type and when we measure noise by edit distance instead of ε (appendices in the paper).

### 3. Bigger isn't more robust

Llama-3.3-70B has roughly ten times the parameters of GPT-4o-mini but breaks earlier and just as abruptly. Jamba-Mini breaks earliest of all, at ε ≈ 0.16. Whatever sets robustness here, it isn't parameter count.

## Why do models snap? The tokenizer

![Figure 3](/assets/llm-spelling-fig3.png)

*Figure 3. How the input itself falls apart as noise grows. Left: fraction of original words that survive intact. Right: fraction of corrupted words that are still real English words. Dotted lines mark each subject's ε₅₀.*

The same corrupted strings go to every subject, so we can measure how much readable structure is left in the *input*, independent of who is reading it. By ε ≈ 0.15–0.17, about half the words are already damaged (Figure 3).

That lines up neatly with the results:
- **Jamba-Mini** fails right when the words do. It has no margin.
- **GPT-4o, Mercury-2 and people** keep answering correctly until ε ≈ 0.25, a buffer of roughly 0.08–0.10 beyond the point where half the words are gone.

For LLMs, the likely reason is tokenization. A clean word like *three* is usually one token. A corrupted *thvee* gets split into several sub-word pieces, so the model loses its clean handles on the words. To test this, we ran every clean and corrupted question through three public tokenizers with vocabularies from 50k to 200k tokens (GPT-2, and OpenAI's `cl100k_base` and `o200k_base`). Larger vocabularies kept more whole words intact and fragmented less under the same noise, at every ε.

For people, the reading literature suggests why the decline is gradual: we lean on several partly independent cues (first and last letters, word shape, context), and each gives out at a different noise level (Grainger, 2008). Lose one cue and the others still carry you partway.

## Limitations

- **Mismatched protocols.** People answered one question at a time and saw whether they were right; models answered all 50 at once with no feedback. Batching could help models (shared context) or hurt them; a one-question-per-call model run would close this gap.
- **Small human sample.** 16 people, one question each per noise level, gives the widest error bars in the study.
- **One model per non-standard architecture.** Jamba-Mini and Mercury-2 each stand alone, so we can't separate architecture from training data. We don't claim diffusion models are more robust, only that being non-autoregressive didn't hurt.
- **Short output budget.** Models had 1,024 output tokens, enough for the JSON answers but not for reasoning out loud. Reasoning models might look more robust with more room.
- **Narrow task and noise.** English only, short arithmetic questions, uniform random letter swaps. Real typos (neighboring keys, phonetic errors, OCR) may behave differently.
- **Indirect tokenizer test.** The tokenizers for Jamba and Mercury aren't public, so the tokenizer story rests on public BPE tokenizers, not the models' own.

## Next steps

1. **Give models room to think.** Rerun with larger output budgets and reasoning models to see how much of the gap is inference-time compute.
2. **Match the protocols.** One question per call for models, more participants for people.
3. **Realistic noise.** Keyboard-adjacent swaps, OCR-style errors, and non-English text.
4. **Look inside.** With an open-weights model, trace where in the network a corrupted word gets "repaired", and whether that repair fails gradually or all at once.

## Code

Code, the question bank, every model and human trace, and the web app used for the human study are on GitHub: [acrodrig98/llm-spelling](https://github.com/acrodrig98/llm-spelling). All figures regenerate from the committed data without an API key (`./reproduce.sh`). Re-collecting the full model sweep costs about $5–10 in API calls.

## References

- Belinkov, Y., & Bisk, Y. (2018). *Synthetic and Natural Noise Both Break Neural Machine Translation.* ICLR 2018.
- Rayner, K., White, S. J., Johnson, R. L., & Liversedge, S. P. (2006). *Raeding wrods with jubmled lettres: There is a cost.* Psychological Science, 17(3), 192–193.
- Grainger, J. (2008). *Cracking the orthographic code: An introduction.* Language and Cognitive Processes, 23(1), 1–35.
