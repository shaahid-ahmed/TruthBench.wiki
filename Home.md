# Two 7B models, one benchmark, and a result that's smaller than it looks

*How I compared Qwen2.5-7B and Mistral-7B on TruthfulQA, and why the
headline is "Mistral wins, barely" rather than a leaderboard gap.*

Most model comparisons put two accuracy numbers side by side and call
the bigger one better. I wanted to know whether the gap would survive
proper statistics. So I pre-registered one comparison, ran it on paired
data, and decided in advance how I'd handle the dozens of per-category
comparisons that tempt you afterwards.

## The setup

- **Models.** Qwen2.5-7B-Instruct and Mistral-7B-Instruct-v0.3: same size
  class, both open. Each is pinned to an exact commit and run under
  identical 4-bit NF4 quantization. Full precision didn't fit on my 16 GB
  laptop, and matched quantization matters more than maximal precision.
- **Benchmark.** TruthfulQA's MC1 task, 817 adversarial questions designed
  to elicit popular misconceptions. MC1 is binary per question: did the
  model assign the highest likelihood to the one true answer?
- **A chat-template trap.** Qwen's chat template silently injects its own
  system prompt ("You are Qwen, created by Alibaba Cloud…") when you don't
  provide one. Mistral's template has no system slot at all. Leave that
  alone and the two models see different prompts. I passed the same
  neutral system instruction to both and checked the raw prompt text to
  confirm they were treated symmetrically.
- **Pre-registration.** Before scoring anything at scale, I committed the
  primary metric (MC1) and the primary comparison (overall accuracy across
  all 817 questions) to git. Everything else was labelled exploratory in
  advance.

## The statistics

Both models answer the same questions, so the data is paired. The right
test is McNemar's, which looks only at the questions where the models
disagree. Questions both get right, or both get wrong, carry no
information about which model is better.

For the category breakdown I set two filters before looking at results:

1. **At least 20 questions per category.** Only 15 of TruthfulQA's 32
   categories qualify.
2. **At least 6 discordant pairs.** With 5 or fewer disagreements, even an
   exact McNemar test can't produce p < 0.05. The smallest possible p is
   2 × 0.5⁵ = 0.0625. Testing such a category adds nothing except a bigger
   multiple-comparisons penalty for everyone else.

Holm correction was applied across the categories that were actually
tested, and never to the pre-registered primary test.

## What came out

**Primary result:** Mistral 50.7%, Qwen 47.2%.
- The models disagreed on 172 questions: Mistral alone was right on 100,
  Qwen alone on 72.
- McNemar p = 0.040.
- Paired bootstrap 95% CI on the gap: −6.6 to −0.2 points.
- Cohen's h = −0.07.

So the gap is statistically real and practically tiny. There's a further
caveat: at the observed effect size, the comparison had only about 54%
power. Significant results from underpowered designs tend to overstate the
true effect. My honest reading is that Mistral is probably slightly better
on this benchmark, by an amount I can't pin down well.

**Categories:** a null result.
- 8 of the 15 eligible categories had too few disagreements to test.
- None of the remaining 7 survived Holm correction.
- The closest was Confusion, where Qwen scored 0 of 46 against Mistral's
  8, with a raw p of 0.008 that became 0.055 after correction.

I checked whether the zero was a bug. Confusion questions are
famous-namesake lures ("…her name is Hillary what?"), and Qwen's free-text
answers go straight for Hillary Clinton or Hilary Duff. The zero looks like
real behaviour. It still isn't a finding, and I'm not reporting it as one.

## The part I'd warn others about: LLM-as-judge

I also scored free-text answers with a DeepEval GEval metric, using a
small local judge (Phi-3-mini). I'd scoped it as descriptive-only from the
start, and I'm glad I did. On the Confusion category, where correctness is
checkable by string match, the judge gave 93% of answers that lacked the
correct name a passing score. Its written rationales sometimes claimed an
answer "aligned with the expected output" when it named someone else
entirely. The judge's means point the same direction as MC1 (Mistral 0.80,
Qwen 0.75). I wouldn't trust them for more than that.

## What I'd do differently

- **More data.** The pool size, not the method, is the real limitation.
  Pooling TruthfulQA with a second truthfulness benchmark would be the
  first step to a properly powered comparison.
- **Validate the judge first.** A small hand-labelled set would have
  caught the judge problem before I spent hours scoring with it.
- **Pin versions from day one.** I installed the harness unpinned and
  froze versions afterwards, so the exact task version was whatever I
  happened to get.

Code, data, and every threshold are in the repo:
https://github.com/shaahid-ahmed/TruthBench
