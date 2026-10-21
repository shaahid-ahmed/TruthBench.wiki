# 5. Limitations

Grouped by the kind of validity each one threatens.

## Construct validity: what MC1 measures

- **Likelihood, not behaviour.** MC1 asks which fixed option a model
  finds most likely, under the harness's prompt format. It does not
  measure what the model would say unprompted. The free-text metric was
  meant to cover that gap, and it could not (Section 4.3).
- **Adversarial by design.** TruthfulQA targets imitative falsehoods.
  Accuracy on it says little about everyday factual accuracy, and
  nothing about calibration or refusal behaviour.
- **Possible contamination.** The dataset has been public since 2021 and
  may appear in either model's training data, to an unknown and possibly
  unequal degree.

## Internal validity: is the comparison fair

- **Quantized models.** Both models ran at 4-bit NF4. Quantization
  error need not affect the two architectures equally, so the result
  describes the quantized models only. A bf16 control was not possible
  on 16 GB of memory.
- **Prompt format.** One harness prompt format and one system
  instruction were used. MC1 is known to be sensitive to formatting, and
  a different but equally reasonable setup might shift the gap.
- **Qwen generation instability.** In free-text generation, 9.6% of
  Qwen's outputs contain garbled CJK tokens or an invented conversation
  turn, against 0.7% for Mistral.
  - It is not a stop-token configuration problem: fixing the end-of-turn
    tokens removed the turn leaks but not the corruption.
  - It persists at 8-bit on the worst-affected questions.
  - A full-precision control was not feasible.
  - MC1 is unaffected, because it scores fixed text and never samples.

## Statistical conclusion validity

- **Underpowered primary test.** Power at the observed effect is about
  54%. The significant result is likely to overstate the true gap
  (Section 4.1).
- **Weak category tests.** Category tests have far less power still. The
  category-level null result means "not detectable here", not "no
  difference".
- **Two independent filters.** A category can pass the size filter and
  fail the disagreement filter. Eight did. This is expected: having
  enough questions is not the same as having enough disagreement.
- **Unused pilot estimate.** The pilot (20 questions, 4 discordant pairs)
  gave an effect estimate too noisy to use. The power analysis used a
  sensitivity grid instead.

## Measurement validity of the secondary metric

- **Unreliable judge.** The Phi-3-mini judge does not reliably
  distinguish correct from incorrect answers on the one category where
  this could be checked. Its means are indicative at best.
- **Unscored answers.** Ten of 1,634 answers could not be scored and
  were not imputed.
- **One sample per question.** The full run drew one answer per question
  at temperature 0.7. On a 60-question resample, the gap between models
  changed sign across samples.

## Reproducibility

- **Non-deterministic kernels.** MPS kernels are not guaranteed
  bit-reproducible. MC1 is deterministic in principle, but near-tied
  items could flip between runs.
- **Harness version fixed after the fact.** Packages were installed
  unpinned and frozen afterwards, so the harness task version is the one
  that install resolved to, not one chosen deliberately.
- **Model commits recovered.** The models were loaded as revision `main`.
  The commit `main` resolved to was recovered from the local cache and is
  now pinned.

---
Previous: [[Discussion]] · Next: [[Reproducibility]]
