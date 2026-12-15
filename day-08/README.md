# Day 08 — Threshold Sweep

## Problem

Choose a billing decision threshold that meets a minimum recall target on development data. Freeze that threshold before evaluating it on a separate test fixture.

## Run

Open [main.ipynb](main.ipynb) in a Python 3 notebook environment and run the cells in order. All scores and labels are embedded.

## Results

| Development recall target | Selected threshold | Precision | Recall |
|---|---:|---:|---:|
| At least two thirds | 0.70 | 66.7% | 66.7% |
| 100% | 0.40 | 60.0% | 100% |

The 0.85 candidate had 100% precision and caught only one of three billing tickets, so it missed both recall targets. When the 0.70 threshold was kept fixed on the separate synthetic test fixture, precision was 50.0% and recall was 33.3%. The test outcome missed the target.

## What I learned

- I filtered candidate thresholds by minimum recall and compared precision among the eligible candidates.
- I saw how a stricter recall target can favor a lower threshold and more false positives.
- I learned to keep the development choice fixed on test and interpret a missed target without tuning on that test set.

This exercise is the threshold-selection component of the Ticket Routing Benchmark with [Day 06](../day-06/README.md) and [Day 07](../day-07/README.md).
