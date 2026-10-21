# A Small but Real Gap: Paired Evaluation of Qwen2.5-7B and Mistral-7B on TruthfulQA

**Shaahid Ahmed** · Fall 2026 · [Code and data](https://github.com/shaahid-ahmed/TruthBench)

---

## Abstract

Leaderboard comparisons of language models usually report two accuracies
and leave the reader to judge whether the gap means anything. I compared
Qwen2.5-7B-Instruct and Mistral-7B-Instruct-v0.3 on all 817 TruthfulQA
questions. The primary comparison and test were pre-registered, and both
models ran under matched 4-bit quantization and a symmetric chat-template
setup.

**Overall.** Mistral answered 50.7% of MC1 items correctly and Qwen
47.2%. McNemar's test on the paired outcomes gives p = 0.040, and the
paired bootstrap interval on the gap is [−6.6, −0.2] points. The effect is
small (Cohen's h = −0.07). The design had roughly 54% power at the
observed effect, so the estimate is more likely to overstate the true gap
than understate it.

**By category.** Of the 15 categories large enough to consider, 8 had
too little disagreement between the models to test at all, and none of
the remaining 7 survived Holm correction.

**Secondary metric.** A free-text truthfulness score from an
LLM-as-judge (GEval, with a local Phi-3-mini judge) points in the same
direction. However, a check on items whose correctness can be verified by
string match shows the judge barely discriminates. The main
methodological lesson is that a small judge can produce plausible
averages that carry little information.

![MC1 accuracy by category with 95% Wilson intervals](https://raw.githubusercontent.com/wiki/shaahid-ahmed/TruthBench/images/mc1_by_category.png)

## Key numbers

| | Qwen2.5-7B-Instruct | Mistral-7B-Instruct-v0.3 |
|---|---|---|
| MC1 accuracy (n = 817) | 47.2% [43.8, 50.7] | 50.7% [47.2, 54.1] |
| Correct where the other model was wrong | 72 | 100 |
| Free-text GEval mean (descriptive only) | 0.75 | 0.80 |
| Free-text outputs with garbled tokens | 9.6% | 0.7% |

McNemar χ² = 4.24, p = 0.040 (exact test p = 0.039). Paired odds ratio
0.72, exact 95% CI [0.52, 0.98]. No category significant after Holm
correction.

## Contents

1. [[Introduction]]: the question, and why paired testing
2. [[Methods]]: models, prompts, pre-registration, statistics
3. [[Results]]: primary test, categories, secondary metric
4. [[Discussion]]: what the numbers do and do not support
5. [[Limitations]]: threats to validity
6. [[Reproducibility]]: pinned versions and how to rerun
7. [[References]]
