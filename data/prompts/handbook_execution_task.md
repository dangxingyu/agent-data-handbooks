Apply the handbook in handbook/SKILL.md to every one of the 400 documents in data/docs.jsonl, exactly as a careful
curator following that handbook would. Read each document. The handbook is the only authority: where it sets a keep
fraction or ranking, follow it; where it is silent, use its evident intent. Do not use handbook/filter.py or any other
code to make decisions (you may use code only for bookkeeping). Write out/labels.jsonl with one line per document:
{"id": "...", "keep": true|false, "reason": "<at most 20 words>"}. Every id must appear exactly once.
In REPORT.md, list where the handbook was ambiguous and how you resolved it.