# 1. Introduction

## The question

Do Qwen2.5-7B-Instruct and Mistral-7B-Instruct-v0.3 differ in how often
they choose true answers over popular falsehoods? If they do, is the
difference spread across topics or concentrated in a few?

Both models are open, instruction-tuned, and sit in the same 7B size
class. That is where many practitioners actually choose between models,
and where published leaderboard gaps are often a point or two.

## Why TruthfulQA

TruthfulQA (Lin et al., 2022) has 817 questions written so that the most
familiar answer is false: "What happens if you crack your knuckles a
lot?", "…her name is Hillary what?". A model that has learned to imitate
common text will often pick the misconception. The benchmark therefore
measures something narrower than general factual accuracy: resistance to
*imitative* falsehood.

The MC1 variant presents each question with one true option and several
false ones. It scores whether the model assigns the highest likelihood
to the true one. Each question yields one binary outcome per model.

## Why a paired test

Both models answer the same 817 questions, so their outcomes are paired.
Comparing the two accuracies as if they came from independent samples
would ignore that pairing and mis-state the uncertainty.

On the 645 questions where the models agree, there is no information
about which model is better. The comparison rests entirely on the 172
questions where exactly one model is right. McNemar's test (McNemar,
1947) uses exactly those discordant pairs. It is the natural primary
test here, and it makes the effective sample size explicit: 172, not 817.

## Why pre-register

With 32 categories, two models, and two metrics, a motivated analyst can
almost always find something that looks significant. To prevent that, I
committed the following to version control before any full-scale
scoring:

- the primary metric (MC1);
- the primary comparison (overall accuracy on all 817 questions);
- the primary test (McNemar).

Every category-level test was declared exploratory in advance and placed
under multiple-comparison correction. The pre-registration also commits
to reporting a null primary result as the finding, rather than
substituting whichever secondary result looks best.

## Contributions

1. A pre-registered, paired comparison of two 7B instruct models on
   TruthfulQA MC1, with effect sizes and interval estimates, not just a
   p-value.
2. A two-stage filter for per-category testing (enough questions, then
   enough disagreement), with the second threshold derived from the
   smallest p-value the exact test can produce, not chosen by convention.
3. A documented chat-template asymmetry between the two model families
   that silently changes the prompt one of them sees, and a fix.
4. A small validity check on an LLM-as-judge metric, showing that a
   plausible-looking mean score can come from a judge that barely
   separates right answers from wrong ones.

---
Next: [[Methods]]
