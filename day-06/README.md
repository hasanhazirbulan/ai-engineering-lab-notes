# Day 06 — Linear Ticket Router

Train a binary logistic regression model from scratch on synthetic support tickets. Two features indicate whether a message contains `invoice` or `password`. The positive class is `billing`.

## Run locally

Open [main.ipynb](main.ipynb) with a Python 3 kernel and run all cells. The fixtures are embedded and the notebook uses the standard library.

## Experiment and results

1. Calculate a logit, apply sigmoid, and make one gradient update. For the introductory billing example, the predicted probability rises from 0.500 to 0.525 and binary cross-entropy drops from 0.693 to 0.644.
2. Train for 100 epochs. On the introductory four-ticket fixture, the majority baseline gets 3/4 correct and the logistic model gets 4/4 correct.
3. Sweep thresholds on the dev fixture and choose the highest billing F1. Break ties using the higher threshold. Apply that choice to the final fixture.

| Dev threshold | Billing precision | Billing recall | Billing F1 |
|---:|---:|---:|---:|
| 0.25 | 0.67 | 1.00 | 0.80 |
| 0.50 | 0.67 | 1.00 | 0.80 |
| 0.75 | 1.00 | 0.50 | 0.67 |

The selected threshold was 0.50. The final four-ticket fixture produced billing precision, recall, and F1 of 1.00. These small synthetic fixtures demonstrate the procedure. They do not estimate performance on real tickets.

## What I learned

- I traced one gradient update and saw why an absent feature contributes zero to its weight gradient for that row.
- I interpreted a positive feature weight as increasing the billing logit when the other feature stays fixed.
- I compared a logistic model and a majority baseline, then selected a threshold on dev and kept it fixed on the final test fixture.
- I saw why identical feature vectors receive identical scores even when their labels differ. A phrase feature such as `charged twice` could capture a distinction the two binary features miss.
