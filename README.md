# Generalist Gaming Agent experiments

A lab notebook for the [Generalist Gaming Agent competition](https://www.kaggle.com/competitions/generalist-gaming-agent). Each entry records a question, a comparison and the failure case that motivates the next change. The repository contains experiment reports only.

| Date | Question | Evidence |
| --- | --- | --- |
| 2026-12-17 | [Does frame differencing improve click selection?](experiments/001-motion.md) | Synthetic paired-frame test, two seeds |

## Reading the results

The synthetic task measures where a heuristic clicks. It cannot measure gameplay or predict an official leaderboard score. Kaggle evaluates a notebook by running the agent across 32 games. A saved notebook version alone does not count as a submission. See the [evaluation protocol](https://www.kaggle.com/competitions/generalist-gaming-agent/data).

The initial test harness, baseline and report were developed with Codex assistance. Competition assets, notebooks and agent code are excluded from this log.
