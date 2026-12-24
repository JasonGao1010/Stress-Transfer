# Measuring what transfers

[Run the analysis](README.md) · [Inspect the evidence](results.md) · [Input definitions](METHOD.md)

A **source** detector chooses a subset of driving scenes. A **target** detector is evaluated on it under the same perturbation. Reversing the pair changes which model supplies the ranking and which supplies the losses.

## Three ways to score the same selection

For a pool of $n$ scenes and budget fraction $b$, select $k=\max(1,\lceil bn\rceil)$. Let $S$ and $T$ be the source and target top-$k$ sets. For target scene score $d_i$, set $\ell_i=\max(d_i,0)$ and define $L(A)=\sum_{i\in A}\ell_i$. The [implementation](analysis/transfer.py) uses three outcomes separately: lost clean detections, their fraction among eligible targets and an NDS-like score drop.

| Measure | Definition | Question |
| --- | --- | --- |
| Overlap | $\#(S\cap T)/k$ | Which scenes recur? |
| Coverage | $L(S)/L(\text{all})$ | How much of the target’s loss is captured? |
| Efficiency | $L(S)/L(T)$ | How close is the selection to the best use of the same budget? |

The target’s top-$k$ selection maximizes captured loss because exchanging a selected scene for a higher-loss one can only increase the sum. When denominators are positive,

$$
\underbrace{\frac{L(S)}{L(\text{all})}}_{\text{coverage}}
= \underbrace{\frac{L(S)}{L(T)}}_{\text{efficiency}}
\underbrace{\frac{L(T)}{L(\text{all})}}_{\text{target loss concentration}}.
$$

This identity explains how high efficiency can coexist with modest coverage. If the target’s failures are spread across many scenes, even the best small test set misses much of the loss. The released field `raw_RiskCoverage` stores efficiency. The field `absolute_target_risk_coverage` stores coverage.

### Ties at the cutoff

Suppose $r$ slots remain for $m$ tied scenes. Assign inclusion probability $r/m$ to each tied scene, one above the boundary and zero below. With independent source and target tie breaking, expected intersection size is $\sum_i p_i^S p_i^T$. Expected captured loss is $\sum_i p_i^S\ell_i$. All target top-$k$ ties have equal loss, so the oracle denominator stays fixed. This gives exact averages without sampling arbitrary rankings. The [worked example](results.md#when-more-overlap-catches-fewer-failures) has unique cutoffs.

## Reference selections

Driving logs differ in traffic density, lighting and opportunities for detection. Two detectors can prioritize the same log even when their within-log rankings carry little transferable information.

- **Log composition.** Keep the number of selected scenes in each acquisition log fixed. Within a log, a uniformly chosen subset captures its sampling fraction times that log’s total loss in expectation.
- **Clean-detection opportunities.** For count loss, preserve each target log’s total failures and distribute them across its clean detections. The expected loss in a selected subset is the log’s observed failure rate times the selected clean-detection count. This is a post hoc control.

Write $E$ for efficiency and $E_0$ for the reference expectation. The fraction of the remaining headroom captured is $(E-E_0)/(1-E_0)$ when that headroom is positive. A negative value means the selected scenes fell below the reference. Adjustments are computed separately within each comparison before summarizing.

## Candidate sets and source choice

Two non-target detectors supply two complete sets. Let $E_{\text{chosen}}$ be the efficiency obtained by choosing the source with higher overlap, averaging uniformly across tied sources. Let $E_{\text{best}}$ be the larger efficiency among those two candidates. Add and subtract $E_{\text{best}}$:

$$
1-E_{\text{chosen}} =
\underbrace{1-E_{\text{best}}}_{\text{available sets}} +
\underbrace{E_{\text{best}}-E_{\text{chosen}}}_{\text{source choice}}.
$$

The first term measures the gap that remains even with perfect choice **between the two complete sets**. Selecting individual scenes from their union would define a different experiment. Both the overlap rule and the oracle use target outcomes, so this decomposition diagnoses an observed gap retrospectively.

The [measurement report](results.md#which-part-of-the-gap-could-better-source-choice-close) divides mean availability regret by mean total regret over target–condition pairs. This weights decisions by the size of their gap.
