
# Pre-registration: The Cost of Checking Too Early

Locked before analyzing the confirm half. Any change after this commit will be reported as a deviation.

## Question

For ASOS tests, how often does a "check at every snapshot and stop at first significance" policy reach a different decision than a single check at the final snapshot, how much does it exaggerate the effect, and how much does a sequential method reduce both?

## Data

- ASOS Digital Experiments Dataset (Liu et al., 2021)
- Confirm half only: the 39 tests labeled `confirm` in `data/experiment_split.csv` (committed before any analysis)

## Rules

**Data**

1. Unit: each test × version × measure combination
2. Snapshot times rounded to 1 decimal
3. Exclude snapshots with missing variance
4. Exclude snapshots where the control mean is 0

**Peeking replay**

5. At each snapshot: z = (mean_t − mean_c) / √(var_t/n_t + var_c/n_c)
6. Peeking decision: sign of z at the first snapshot with |z| > 1.96; 0 if it never crosses
7. Patient decision: same rule at the last snapshot only

**Results**

8. Main result: disagreement rate between peeking and patient decisions
9. Exaggeration: relative difference (diff / mean_c), among combinations that stopped before the last snapshot; median ratio and share > 1. Raw difference reported as a check.

**Safe method**

10. mSPRT on the relative scale, α = 0.05 (stop when the score passes 20)
11. τ = 0.0090, fixed from the explore half. Not recomputed.
12. Wait cost: median extra days, among combinations where both methods made a call

**Uncertainty**

13. Cluster bootstrap: resample whole tests, 2,000 draws, seed 20261220; report the middle 95% range

**Reporting**

14. All results reported whatever they show. "Peeking rarely changed decisions" is a valid finding.

## Explore-half results (for reference only, not the reported result)

| Result                   | Estimate | 95% range    |
| ------------------------ | -------- | ------------ |
| Peeking disagreement     | 30%      | 22–39%      |
| Safe disagreement        | 15%      | 9–22%       |
| Reduction                | 15 pts   | 6–24 pts    |
| Exaggeration (relative)  | 2.7×    | 1.8–6.1×   |
| Extra wait (safe method) | 2 days   | not computed |
