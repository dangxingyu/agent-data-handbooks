# Agents that read the data: assets

Write-up: https://dangxingyu.github.io/agent-data-handbooks/

Forty-eight coding agents (32 Codex gpt-6.3-astra, 16 Gemini Neon) read documents from four ClimbLab clusters
(c12 home and hobby, c6 science and medicine, c7 plants and animals, c11 software), labelled each 0/1/2 with a note,
and wrote a curation handbook per agent; each cluster's agents also wrote a team handbook.
Document ids are ClimbLab ids of the form `c<cluster>-<shard>-<index>`; document text is not redistributed here.
Email addresses quoted from web pages in notes and reasons are replaced by `[email]`.

| Path | Contents |
|---|---|
| `handbooks/` | Team handbook and the individual handbook with the largest held-out lead, per cluster, with usage and results (`handbooks/README.md`, `results.csv`, zip). |
| `handbooks/all/<name>/SKILL.md` | All 68 handbooks: 48 Codex (`cKxN`), 16 Neon (`neon*`), 4 team (`team-cK`); `meta.json` gives model and reasoning effort. |
| `data/judgments/cK.jsonl.gz` | Every judgment the agents made (303,918): `doc_id, agent, model, effort, label, note, t`. |
| `data/heldout/sample_ids.json` | The 400 held-out documents per cluster (shard 060, never shown to agents). |
| `data/heldout/judge_labels.jsonl` | Blind labels of those 1,600 documents by Claude Fable 5.2, gpt-6.3-astra and gemini-4-neon. |
| `data/heldout/executions/` | Keep/drop decisions of each handbook (`handbook-*`) and 0-5 scores of the two fixed-prompt baselines (`baseline-*`), each executed by a fresh Codex session over the 400 documents. |
| `data/prompts/` | Judge rubric, the two baseline scoring guides, and the instructions given to the executing sessions. |
| `data/page_numbers.json` | Every number on the write-up page. |
| `fig/` | Figures on the page. |
