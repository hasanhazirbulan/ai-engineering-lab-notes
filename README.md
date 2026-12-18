# AI Engineering Lab Notes

Reproducible Python notebooks by Hasan Hazirbulan. Each lab isolates one AI engineering technique using a small synthetic fixture and checks you can run locally.

The series follows a support-ticket workflow from data quality and leakage-safe splitting through retrieval, routing, and evaluation. Days 06–08 form a single routing study covering model training, review policies, and threshold selection.

For an end-to-end software project, see the [Dataset Management API](https://github.com/hasanhazirbulan/dataset-management-api).

## Project retrospective

**Problem.** Headline accuracy hides leakage, imbalance and calibration issues.

**Engineering decision & trade-off.** Isolate one failure mode per reproducible synthetic notebook in a ticket-routing workflow.

**What changed / evidence.** Labs compare equal-accuracy scores, leakage-safe splits, threshold and calibration behavior. These are educational fixtures.

**What I would do differently today.** Add larger independent fixtures and repeated runs; integrate the techniques into a single benchmark pipeline.


## Project index

| Day | Project | What you can reproduce |
|---|---|---|
| 01 | [AI Dataset Inspector](day-01/README.md) | Audit a six-row CSV for missing text, invalid labels, duplicates, and conflicting annotations. |
| 02 | [Imbalanced Classifier Scorecard](day-02/README.md) | Compare two prediction sets with equal accuracy and different billing recall and macro-F1. |
| 03 | [Ticket Dataset Builder](day-03/README.md) | Import overlapping CSV batches without duplicating IDs and export three verified tickets to JSONL. |
| 04 | [Leakage-Safe Dataset Splitter](day-04/README.md) | Keep conversations isolated across train, dev, and test and reproduce a saved split manifest. |
| 05 | [Lexical Ticket Search](day-05/README.md) | Rank tickets with word overlap and TF-IDF, then compare Recall@1 and Recall@2. |
| 06 | [Linear Ticket Router](day-06/README.md) | Train logistic regression with two binary features and select a billing decision threshold. |
| 07 | [Ticket Triage Benchmark](day-07/README.md) | Compare automatic and manual-review routing policies and reproduce a JSON benchmark report. |
| 08 | [Threshold Sweep](day-08/README.md) | Select a threshold under a recall constraint and check it on a separate fixture. |
| 09 | [Calibration Check](day-09/README.md) | Compare Brier scores and observed rates for two prediction sets with equal accuracy. |

## Run the notebooks

Use a Python 3 kernel in Jupyter or another notebook editor. Open a project's notebook and run its cells from top to bottom. The notebooks use only the Python standard library. For Day 01, start the notebook with its project folder as the working directory so it can find the included CSV.

## Read the results

The notebooks use synthetic fixtures small enough to verify by hand. The numbers illustrate data-quality and evaluation behavior on those fixtures. Each project's README explains its input, how metrics are counted, and what the checks cover.
