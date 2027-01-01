# Numerical conservation scale

**Evidence review — 2027-01-01**

## Retained input

- Repository artifact: `results/sensitivity_summary.json`
- Git blob SHA: `1391ba4e15fc5d98eaf9586982f737e613a092cb`

This review uses the retained artifact at the revision identified above. Numerical comparisons are secondary calculations from the archived values, where applicable; no raw-observation reprocessing or fresh pipeline/test execution is claimed.

## Finding

Max energy drift across 32 trials = 1.3113e-8; max angular momentum drift = 5.1799e-14; maximum eccentricity excursion = 0.013261.

## Interpretation boundary

Phase prior is an independent uniform sensitivity experiment, not an orbital posterior.

## Next validation experiment

Double integration span and halve timestep at the most extreme phase draw before interpreting stability.

Record the input revision, analysis configuration, exclusions, and uncertainty definition alongside future results; retain the archived baseline for comparison.
