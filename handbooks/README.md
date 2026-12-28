# Curation handbooks for four ClimbLab clusters

Each `SKILL.md` is a handbook written by agents that read the cluster: a threshold for keeping a document, then the
hard cases, each decided with a cited document id (`shard-index` within the cluster). Per cluster there are two:

- `team_SKILL.md`: written together by the cluster's 12 agents in the last hour, after about 70,000 judgments.
- `best_individual_SKILL.md`: the single-agent Codex handbook with the largest held-out lead over the FineWeb-Edu
  classifier. That lead mostly reflects a stricter keep fraction (within a cluster, lead and keep fraction correlate
  at -0.5 to -0.95, and the team handbook sits on the same trend), so at equal keep fraction it is not better than the
  team handbook. The pick was made on the same 400 documents it is reported on; choosing on one half and scoring on
  the other lowers its lead by only 0.01-0.03.

## How to apply

A handbook is executed by a capable model reading each document; it is not code. The instruction used in the evaluation:

```
Apply the handbook in handbook/SKILL.md to every one of the 400 documents in data/docs.jsonl, exactly as a careful
curator following that handbook would. Read each document. The handbook is the only authority: where it sets a keep
fraction or ranking, follow it; where it is silent, use its evident intent. Do not use handbook/filter.py or any other
code to make decisions (you may use code only for bookkeeping). Write out/labels.jsonl with one line per document:
{"id": "...", "keep": true|false, "reason": "<at most 20 words>"}. Every id must appear exactly once.
In REPORT.md, list where the handbook was ambiguous and how you resolved it.
```

## Held-out results (400 unseen documents per cluster, 3 blind judges, 0-2 scale)

Columns are keep fraction, then mean judge label of kept documents minus a baseline keeping the same number of
documents: the FineWeb-Edu classifier, and Codex scoring with a generic quality prompt close to the judges' rubric.

| cluster | team handbook | keep | vs FW-Edu | vs generic | best individual | keep | vs FW-Edu | vs generic |
|---|---|---|---|---|---|---|---|---|
| c12 home & hobby | `c12/team_SKILL.md` | 47% | +0.36 | -0.01 | `c12/best_individual_SKILL.md` (c12x10) | 38% | +0.47 | +0.00 |
| c6 science & medicine | `c6/team_SKILL.md` | 44% | +0.22 | -0.13 | `c6/best_individual_SKILL.md` (c6x11) | 36% | +0.38 | -0.01 |
| c7 plants & animals | `c7/team_SKILL.md` | 32% | +0.25 | -0.03 | `c7/best_individual_SKILL.md` (c7x5) | 18% | +0.34 | +0.08 |
| c11 software | `c11/team_SKILL.md` | 74% | +0.30 | -0.01 | `c11/best_individual_SKILL.md` (c11x10) | 60% | +0.43 | -0.00 |

`results.csv` has every handbook (48 Codex, 16 Neon, 4 team). Write-up: https://dangxingyu.github.io/agent-data-handbooks/
