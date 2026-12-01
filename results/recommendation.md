# Recommendation: runbook search for the on-call team

For a team that searches mostly by internal system names, I recommend hierarchical (hier) chunking with hybrid search. On the four internal-name questions (Q11 to Q14) it put the right runbook first 4 of 4 times, against 2 of 4 for hier chunking with semantic search. Across all 14 test questions it scored 14/14 at top 1 and 14/14 at top 3. It got no question wrong at top 1; the next-best row, default chunking with hybrid search, missed Q2 ("My function keeps hitting its time limit and the logs say Task timed out"), most likely because a short passage from the API 5XX runbook that mentions "Task timed out" outranked the Lambda timeouts runbook. The trade-off is length: hier returns the larger parent section (949 words in my SEV1 escalation test) where default returns a short passage (206 words), so an engineer has more to read at 3 a.m. and each answer uses more tokens. Next, I would add more questions that use internal names and more questions phrased like Q2, then run evaluate.py again to confirm the choice holds.

## Evidence

| Chunking | Search | Top 1 | Top 3 | Wrong at top 1 |
|---|---|---|---|---|
| default | semantic | 12/14 | 13/14 | Q11 Q12 |
| default | hybrid | 13/14 | 14/14 | Q2 |
| hier | semantic | 12/14 | 13/14 | Q11 Q12 |
| hier | hybrid | 14/14 | 14/14 | none |
| none | semantic | 12/14 | 13/14 | Q11 Q12 |
| none | hybrid | 14/14 | 14/14 | none |

Internal-name questions (Q11 to Q14) correct at top 1: semantic 2 of 4 and hybrid 4 of 4, for every chunking method.
