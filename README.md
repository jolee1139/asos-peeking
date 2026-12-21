
# The Cost of Checking Too Early

How often does checking A/B test results too early lead to the wrong call? This project replays 78 real e-commerce experiments from ASOS as if a team checked them at every snapshot and stopped at the first significant result, then compares that decision with waiting until the end, and with a sequential test designed for continuous monitoring.

## Results

Reported from the **39 held-out tests** (204 test × version × measure combinations), analyzed once under a [pre-registered plan](docs/preregistration.md).

|                                             | Checking at every snapshot | Sequential test (mSPRT) |
| ------------------------------------------- | -------------------------- | ----------------------- |
| Decision differs from waiting until the end | 34% (95% range 25–45%)    | 19% (13–26%)           |
| False early calls                           | 70                         | 23                      |
| Early "winners" still winners at the end    | 53%                        | 71%                     |
| Typical exaggeration of the effect          | 2.3× (1.7–4.4×)         | —                      |
| Typical extra wait vs peeking               | —                         | 1.5 days                |

**In short:** checking at every snapshot and stopping at the first significant result led to a different decision about a third of the time and overstated effects about 2.3×. A sequential test cut disagreement by 15 percentage points (95% range 7–24) and false calls by about two-thirds, typically costing 1.5 extra days. It missed 16 effects that were significant at the end.

Results replicated the exploratory half (30% vs 15% disagreement, 2.7× exaggeration). There were no deviations from the pre-registered plan.

![Example: test 036afc crosses the significance line around day 5 but ends with no significant difference](figures/example_036afc.png)

*Example: a team checking daily would have stopped test 036afc around day 5 and called it a loss. With the full data, it showed no significant difference.*

For a non-technical summary, see the [one-page memo](docs/memo.md).

## Approach

1. **Data:** summary statistics (mean, variance, sample size) per variant, recorded twice daily while each experiment ran.
2. **Peeking replay:** a two-sample z-test at every snapshot; stop at the first |z| > 1.96.
3. **Patient reference:** the same test at the final snapshot only.
4. **Safe method:** mSPRT on the relative difference, α = 0.05, with the mixing parameter τ fixed from the exploratory half.
5. **Uncertainty:** cluster bootstrap resampling whole experiments (2,000 draws).

## Keeping the analysis honest

- Experiments were randomly split 50/50 into exploratory and confirmatory halves **before** looking at any results.
- Every analysis choice was made on the exploratory half, then locked in a pre-registration (git tag `preregistration`) before the confirmatory half was opened.
- The confirmatory analysis was run once, unchanged.

## Limitations

- **No ground truth.** The end-of-test result is a reference point, not the true effect. Findings describe disagreement with it, not "wrong" decisions.
- **Unknown stopping rule.** ASOS ended experiments using an unpublished rule, so final results may themselves be slightly selected.
- **Early periods can differ for reasons besides chance**, such as day-of-week patterns or novelty effects. These weren't separately modeled.
- **Small sample:** 39 experiments per half, hence wide uncertainty ranges.
- Per the dataset authors, results don't represent ASOS's overall business.

## Repository

- `notebooks/01_data_orientation.ipynb`: data structure, missing data, explore/confirm split
- `notebooks/02_explore.ipynb`: building the replay and making analysis choices (exploratory half only)
- `notebooks/03_confirm.ipynb`: the pre-registered run on the confirmatory half
- `docs/scope.md`: project scope
- `docs/preregistration.md`: the locked analysis plan
- `data/experiment_split.csv`: which experiments are in each half

## Reproduce

1. Download `asos_digital_experiments_dataset.csv` from [OSF](https://osf.io/64jsb/) into `data/raw/`.
2. Create the environment: `conda create -n asos python=3.11 -y && conda activate asos && pip install -r requirements.txt`
3. Run the notebooks in order.

## Data and references

- Data: ASOS Digital Experiments Dataset, Liu, Cardoso, Couturier & McCoy (2021), *Datasets for Online Controlled Experiments*, NeurIPS Datasets and Benchmarks Track. Licensed under CC BY 4.0. https://arxiv.org/abs/2111.10198
- Johari, Koomen, Pekelis & Walsh (2017). *Peeking at A/B Tests: Why it matters, and what to do about it.* KDD.
