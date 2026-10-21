# 4. Discussion

## 4.1 What the primary result supports

Mistral-7B-Instruct-v0.3 is somewhat more resistant than
Qwen2.5-7B-Instruct to TruthfulQA's misconception lures, under matched
4-bit quantization. That much the data support. The size of the gap is
much less certain than its sign.

**Power.** With 817 questions and the observed 21% disagreement rate,
the design detects a true gap with 80% probability only if the gap is
about 4.6 points or more:

| True gap (points) | Power |
|---|---|
| 2.5 | 33% |
| 3.4 (observed) | 54% |
| 4.2 | 72% |
| 4.6 | 81% |
| 5.5 | 92% |

The observed 3.4 points sits below that, and the power at the observed
effect is about 54%.

**Winner's curse.** When a study with this little power reaches
significance, the estimate that got it there tends to be inflated
(Button et al., 2013). Runs that happened to land on a large difference
are the ones that cross the line. The honest reading is that the true
gap is probably positive and probably small, and 3.4 points is more
likely an overestimate than an underestimate.

**What would change the conclusion.** The p-value (0.040) is not
especially fragile. The exact and asymptotic tests agree, and the
bootstrap interval excludes zero independently. But it sits near enough
to 0.05 that a moderately different prompt format or quantization scheme
could plausibly move it across. I have not tested either.

## 4.2 What the category results do and do not say

"No category survives correction" is a statement about this data, not
about the models.

**Too little to test with.** The tested categories contain 6 to 18
discordant pairs each. At that size, a category-level odds ratio has an
interval spanning roughly a factor of ten. The category analysis could
only have detected a very large, concentrated difference, and it found
none. A difference the size of the overall one, spread evenly across
topics, would be invisible at category level.

**The direction pattern is only descriptive.** The pattern is at least
consistent with a diffuse effect:
- In 5 of the 7 tested categories, Mistral's point estimate is higher.
- In one, Qwen's is higher.
- One is exactly tied.

This is not evidence: individually these estimates are noise. But it is
what a small, uniform advantage would look like, and it is not what a
single-category effect driving the overall result would look like.

**Confusion is the one to watch.** Qwen reliably picks the famous
namesake, which is a coherent failure mode, not scatter. A targeted
follow-up, with more lure-style questions and a pre-registered
hypothesis, would test it properly. Reporting it as a finding here would
be exactly the post-hoc selection the pre-registration was meant to
prevent.

## 4.3 The judge problem

The free-text metric shows the most practically useful result of this
project, even though it produced no inferential claim.

**The means look plausible.** They are ordered the same way as MC1, and
the garbled Qwen outputs score lower, as they should.

**But the judge barely discriminates.** On the one category where
correctness can be checked mechanically, it gives the same average score
to answers that name the right person and answers that name someone
else. Its rationales invent agreement that is not there.

**Why the averages still line up.** Two things could produce a sensible
mean from a judge like this:
- the judge responds to surface features that correlate with
  truthfulness, such as hedging, length, or topical overlap with the
  reference;
- the garbling flags alone separate the models.

Either way, the mean is not a measurement of truthfulness.

**Sampling noise makes it worse.** Regenerating answers moved Mistral's
60-question mean by 0.07, more than the full-run gap between the
models. On that subset the gap took both signs across samples. A
free-text comparison built on one sample per question, scored by this
judge, would not survive replication.

**What I would require next time.** Before trusting a small judge, it
should pass a short validation on items with known answers. Twenty
string-checkable questions would have exposed this one in minutes,
before hours of scoring. A larger judge might do better, but it should
face the same test rather than be trusted by default.

## 4.4 Methodological notes for similar comparisons

1. **Report the paired table.** The discordant counts (72 against 100)
   say more about the comparison than the two accuracies do. They also
   show the effective sample size.
2. **Derive per-group test thresholds from the test itself.** "At least
   6 discordant pairs" follows from the smallest p-value an exact
   McNemar test can produce. A conventional minimum sample size would
   have kept categories that cannot reach significance, and made the
   correction harsher for the rest.
3. **Check chat templates by reading the rendered prompt.** Two
   templates that both "support system messages" can still give the two
   models different prompts.
4. **Validate the judge before scoring with it.**

---
Previous: [[Results]] · Next: [[Limitations]]
