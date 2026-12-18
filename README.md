# The Cost of Checking Too Early

Replaying 78 real A/B tests from ASOS to measure how often checking results
every day (and stopping early) leads to a different decision than waiting
until the end, and how much it exaggerates the measured improvement.

**Status:** Phase 1 (scope) complete. See [docs/scope.md](docs/scope.md).

## Data
ASOS Digital Experiments Dataset (Liu et al., 2021), available on the
Open Science Framework. Download it into `data/raw/`.

## Structure
- `data/raw/`: original dataset, never edited
- `data/processed/`: derived files
- `notebooks/`: analysis
- `docs/`: scope and pre-registration
