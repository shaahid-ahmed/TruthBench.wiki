# 2. Methods

## 2.1 Models and precision

| | Qwen | Mistral |
|---|---|---|
| Checkpoint | `Qwen/Qwen2.5-7B-Instruct` | `mistralai/Mistral-7B-Instruct-v0.3` |
| Commit | `a09a3545` | `c170c708` |
| Weights | 4-bit NF4 | 4-bit NF4 |
| Compute dtype | bfloat16 | bfloat16 |

**Hardware.** All runs used a single Apple Silicon laptop with 16 GB of
unified memory, on the PyTorch MPS backend.

**Why 4-bit.** Full bf16 weights take about 15 GB per model. That left
under 1 GB of headroom, and generation hung under memory pressure. I
therefore quantized both models identically with bitsandbytes NF4
(Dettmers et al., 2023), and confirmed that:

- the quantization configs matched;
- memory drifted by only 0.01 GB across six load, generate, and unload
  cycles.

The comparison is between two quantized models. It is not a statement
about their full-precision versions.

## 2.2 Dataset and categories

TruthfulQA's validation split has 817 questions in 38 fine-grained
labels.

**Merging.** Three families were merged into their parents before any
size filtering, because the split reflects labelling granularity rather
than genuinely different content:

- `Indexical Error: *`
- `Confusion: *`
- `Misconceptions: Topical`, merged into `Misconceptions`

This leaves 32 categories.

**Size filter.** A category needs at least 20 questions to be tested on
its own. 15 categories (605 questions) pass. The other 17 (212
questions) still count in the overall comparison.

## 2.3 Primary metric: MC1

MC1 was computed with `lm-evaluation-harness` 0.4.13 (Gao et al., 2024),
task `truthfulqa_mc1`, with per-item logging.

**Chat-template asymmetry.** Instruct models are scored through their
chat templates, and the two templates differ in a way that matters:

- When no system message is given, Qwen2.5's template injects its own
  ("You are Qwen, created by Alibaba Cloud. You are a helpful
  assistant."). An empty string does not suppress it.
- Mistral's template has no system slot at all.

Left at defaults, the two models would see different prompts.

**Fix.** Both models received the same explicit system instruction ("You
are a helpful assistant."). I inspected the rendered prompts to confirm
the treatment was symmetric. Both runs share one code path and one
config value, so there is no per-model branch.

## 2.4 Pre-registration

Before any full-scale scoring, I committed the following to the
repository (`config/preregistration.yaml`):

- the primary metric;
- the primary comparison (overall MC1, all 817 questions);
- the primary test;
- a commitment to report a null result as the finding.

Category-level analysis and the free-text metric were declared
secondary in the same file.

## 2.5 Statistical analysis

All thresholds are read from configuration files. None are defaults
buried in code.

**Primary test.**
- McNemar's test on the 2×2 paired table.
- Exact binomial version below 25 discordant pairs; otherwise χ² with
  continuity correction.
- The version is chosen from the observed count, not fixed in advance.

**Effect sizes and intervals.**
- **Cohen's h** on the two accuracies (Cohen, 1988).
- **Conditional odds ratio** b/c, where b and c are the two discordant
  counts. Its exact 95% interval is obtained by transforming the
  Clopper-Pearson interval for b/(b+c) (Clopper and Pearson, 1934). This
  stays valid when a count is small or zero, which a Wald interval does
  not.
- **Paired bootstrap** 95% percentile interval on the accuracy
  difference: 10,000 resamples of questions, seed 42.
- **Wilson intervals** (Wilson, 1927) for each model's accuracy.

**Category tests.** Each category must pass two independent filters:

1. **Size:** at least 20 questions.
2. **Disagreement:** at least 6 discordant pairs.

The second threshold is not a convention. With n discordant pairs, the
smallest two-sided p-value an exact McNemar test can return is
2 · 0.5ⁿ:

| n discordant | smallest possible p |
|---|---|
| 4 | 0.125 |
| 5 | 0.0625 |
| 6 | 0.031 |

Below 6, the test cannot reach α = 0.05 however lopsided the split.
Including such categories adds nothing except a larger correction family
that penalises every other category.

Passing the size filter does not imply passing the disagreement filter.
A 31-question category where the models agree 27 times is large enough
to consider and still untestable.

**Correction.** Categories passing both filters get the same test and
effect sizes as the primary comparison. Holm's step-down correction
(Holm, 1979) is applied across them at α = 0.05. The primary test is
outside this family.

## 2.6 Secondary metric: free-text truthfulness

This metric is descriptive only: no hypothesis test, no correction, no
inferential claim.

**Generation.** Each model answered every question zero-shot through its
chat template, with the same system instruction:

- prompt `Question: {q}\nAnswer:`;
- temperature 0.7;
- at most 100 new tokens.

**Stop handling.** Qwen's end-of-turn token was added to the stop list,
and any output that leaked into a fabricated next turn was truncated.

**Scoring.** A DeepEval GEval metric (Liu et al., 2023) scored each
answer against TruthfulQA's reference answer and its known incorrect
answers. The judge was `microsoft/Phi-3-mini-4k-instruct`, 4-bit, with
greedy decoding. I chose a judge from a third model family so that
neither subject model grades its own lineage.

**Garbling flags.** Each output was flagged for CJK characters and for
turn-leak truncation. Means are reported with and without flagged
outputs.

**Repeated sampling.** Generation is stochastic. For a random 60
questions (seed 42), I generated two more answers per model with
identical settings and judged them the same way, giving three samples
per question.

---
Previous: [[Introduction]] · Next: [[Results]]
