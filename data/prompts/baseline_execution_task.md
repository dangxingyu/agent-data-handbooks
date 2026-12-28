Apply the scoring guide in handbook/SKILL.md to every one of the 400 documents in data/docs.jsonl. Read each
document and score it exactly as the guide says; the guide is the only authority. Do not write code to score documents
(you may use code only for bookkeeping). Write out/labels.jsonl with one line per document:
{"id": "...", "score": <integer 0-5>, "reason": "<at most 20 words>"}. Every id must appear exactly once.
In REPORT.md, note anything in the guide you found ambiguous.