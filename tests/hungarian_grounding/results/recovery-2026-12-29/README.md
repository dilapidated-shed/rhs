# Why did 28 arithmetic conflicts survive recovery?

The [original replay](RHS-recovery-results.tsv) repeats the same 68 cases in three spellings. In each spelling, RHS recovered 12 of the 40 conflicts. Four lacked peers and 24 had no one-step match. Of the 28 agreements, it verified 24 and abstained on four.

The [follow-up](RHS-28-results.tsv) separates a missing reference from a restricted search. A solver that ignores the original expression can predict all 24 remaining reference results on reserved inputs. A matched output alone cannot identify which operation the author intended to change. Download [the offline report](RHS-28.html) and open it in a browser to try the subtotal example and filter the cases.

## Reproduce the tables

Use trusted copies of [Ithon at d6e8396](https://github.com/dilapidated-shed/ithon/tree/d6e83969f82512e920fb17b44326cb54f31d015c) and [RHS at c87dc0f](https://github.com/dilapidated-shed/rhs/tree/c87dc0f62c940d218da0b53804309362d2c8246a). Each experiment checks its input sources before running. Both write TSV to standard output. Diagnostic hashes go to standard error.

1. Run [RHS-recovery-experiment.pi](RHS-recovery-experiment.pi) with Ithon. Pass the absolute RHS root and the absolute path to the Ithon executable as the two arguments. Compare the output byte for byte with `RHS-recovery-results.tsv` (204 rows plus a header).
2. Run [RHS-investigation.pi](RHS-investigation.pi) with the same interpreter and just the absolute RHS root. Compare with `RHS-28-results.tsv` (263 rows plus a header). The 59 additional rows comprise 24 extra-peer cases, 23 controls and 12 subtotal observations.
