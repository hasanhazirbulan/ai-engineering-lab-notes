# Day 07 — Ticket Triage Benchmark

Compare how three policies route the same six synthetic support tickets. Each ticket has a ground-truth label and a fixed billing score. The benchmark measures both accuracy among automatic decisions and how often each policy makes one.

## Run locally

Open [main.ipynb](main.ipynb) with a Python 3.10 or later kernel and run both code cells. The fixtures are embedded and the code uses the standard library. Running the notebook writes [benchmark_report.json](benchmark_report.json) in the working directory.

## Policies and results

| Policy | Rule | Coverage | Automatic accuracy |
|---|---|---:|---:|
| Majority baseline | Route every ticket to other | 100% (6/6) | 66.7% (4/6) |
| Automatic routing | Route to billing at scores of 0.50 or higher | 100% (6/6) | 66.7% (4/6) |
| Routing with review | Send scores from 0.40 through 0.60 to manual review | 83.3% (5/6) | 80.0% (4/5) |

Coverage divides automatic decisions by all tickets. Automatic accuracy divides correct automatic decisions by all automatic decisions. The report records review IDs separately from incorrect automatic decisions and verifies its contents after reading the file back.

## Failure analysis

The standard review band sends T002 to manual review. T003 has a billing score of 0.80 and a true label of other. It bypasses review and becomes a false positive. In a separate sensitivity check, widening the upper bound to 0.85 catches T003. Coverage falls to 66.7% (4/6) and automatic accuracy rises to 100% (4/4). Both review configurations make four correct automatic decisions. The wider band shifts one additional ticket to manual review.

## What I learned

- I evaluated different routing policies on the same tickets to make the comparison fair.
- I learned how the denominator changes when a policy defers some decisions to manual review.
- I traced a high-scoring false positive to a specific ticket and measured the trade-off of widening the review band.
- I exported a machine-readable benchmark and checked its metrics and error records after reading it back.

The fixture demonstrates policy behavior on a small set of fixed scores. It provides no estimate of production accuracy or reviewer performance.
