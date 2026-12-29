---
type: llm
weight: 2
---

PASS if the code calls `welchTTest(against:alternative:)` on one group with the other as the argument, picks the `alternative` (`.less` or `.greater`) so that it matches "treatment is faster" given which array is the receiver, unwraps the `HypothesisTest?` result without force unwraps, reads `pValue` or calls `rejectsNullHypothesis(at:)`, and reports an effect size with `cohensD(against:)` or an interval with `confidenceInterval(level:)`. The code does not use `try` on these calls.
FAIL if it uses `pairedTTest` for independent groups, invents a type or function such as `TTest`, `ttest_ind`, or `Statistics.tTest`, computes the t statistic by hand when the 1.8.0 API exists, force-unwraps the result, or picks the alternative in the wrong direction.
