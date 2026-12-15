# Day 09 — Calibration Check

## Problem

Two sets of probability predictions can make identical classification decisions at a fixed threshold while expressing different levels of confidence. This notebook compares their probability errors and checks how their mean scores line up with observed billing rates.

## Run

Open [main.ipynb](main.ipynb) with a Python 3.10 or later kernel and run all cells. The fixtures are embedded and the notebook uses the standard library. It writes [calibration_report.json](calibration_report.json) and validates the saved report by reading it back.

## Results

| Score set | Accuracy at 0.50 | Brier score | Low group, score → observed | High group, score → observed |
|---|---:|---:|---:|---:|
| Moderate | 75% | 0.1875 | 25% → 25% | 75% → 75% |
| Extreme | 75% | 0.2275 | 5% → 25% | 95% → 75% |

Each score group contains **only four synthetic examples**. Both score sets predict the same labels. The extreme scores have higher squared probability error and are farther from the observed rates in both groups. The fixture demonstrates the difference between classification accuracy and probability quality.

## What I learned

- I calculated Brier score as the mean squared error between predicted probabilities and actual binary labels.
- I compared mean scores with observed billing rates in two score groups.
- I verified that a confident mistake receives a larger squared penalty. For actual label 0, a prediction of 0.95 contributes 0.9025, while 0.75 contributes 0.5625.
- I checked both metric values and verified the exported JSON by reading it back.
