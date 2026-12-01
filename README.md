# Runbook RAG Search on Amazon Bedrock Knowledge Bases

An on-call engineer types an alarm, error code or symptom, and gets the exact runbook passages back, best match first, each with its score and source file. Source text only, never a made-up answer.

Built as part of Cloudboosta's *AI-Native Cloud* programme (Week 3 assignment), for Harbourline Freight, a fictional delivery company with 12 runbooks and SOPs.

## The question I tested

Which **chunking method** and which **search type** find the right runbook most reliably?

- **Chunking** decides how documents are cut before they are indexed:
  - **default:** small fixed-size pieces (around 200 words)
  - **hier (hierarchical):** searches small child pieces, returns the bigger parent piece they belong to
  - **none:** each runbook stays whole
- **Search type:**
  - **semantic:** matches meaning
  - **hybrid:** meaning plus exact keywords

The same 12 runbooks were indexed three times, once per chunking method, each as its own Knowledge Base data source. Each runbook carries metadata (team, service, year).

## Results (14 test questions)

| Chunking | Search | Top 1 | Top 3 | Wrong at top 1 |
|---|---|---|---|---|
| default | semantic | 12/14 | 13/14 | Q11 Q12 |
| default | hybrid | 13/14 | 14/14 | Q2 |
| hier | semantic | 12/14 | 13/14 | Q11 Q12 |
| **hier** | **hybrid** | **14/14** | **14/14** | none |
| none | semantic | 12/14 | 13/14 | Q11 Q12 |
| none | hybrid | 14/14 | 14/14 | none |

**Questions using bare internal names (Q11 to Q14), correct at top 1:** semantic 2 of 4, hybrid 4 of 4, for every chunking method.

Full scores: [results/evaluation.json](results/evaluation.json)

## What the results show

1. **Search type mattered more than chunking.** Semantic search missed the bare names `freight-web` and `freight-orders` (Q11, Q12) with every chunking method. Hybrid fixed them every time, because its keyword half matches exact names that carry no meaning to compare.
2. **Small pieces can be fooled.** Default chunking with hybrid search missed Q2 ("My function keeps hitting its time limit and the logs say Task timed out"). The words "Task timed out" also appear in one passage of the API 5XX runbook, so at the size of a single passage the wrong runbook looked like the better match. Bigger pieces show what a document is mainly about.
3. **No chunking matches weakly.** For "How fast must a SEV1 page be acknowledged before it escalates?", the whole on-call handbook scored 0.419 with no chunking, against 0.687 with default and hierarchical chunking. Indexed as one piece, its meaning is diluted by every other topic in it.
4. **Out-of-date documents must be filtered, not just ranked lower.** For "The depot VPN tunnel is down", the current 2026 runbook came first (0.683) but the superseded 2024 runbook was right behind it (0.650). In RAG, everything in the top results reaches the model, so the old instructions would sit next to the new ones. A `year = 2026` metadata filter removed the old runbook entirely.

## My recommendation

**Hierarchical chunking with hybrid search.** It was the only setup to score 14/14 at top 1 while also matching confidently on long documents. The trade-off is length: it returns the larger parent section (949 words in the SEV1 test) where default returns a short passage (206 words), so there is more to read at 3 a.m. and each answer uses more tokens.

Full recommendation: [results/recommendation.md](results/recommendation.md)

## Screenshots

**Semantic vs hybrid on the bare name freight-web.** Semantic misses it; hybrid puts the right runbook first

![Semantic vs hybrid](screenshots/cli-semantic-vs-hybrid.png)

**The year filter removes the superseded 2024 VPN runbook**

![Year filter](screenshots/cli-year-filter.png)

**The same question with each chunking method**

![Chunking comparison](screenshots/cli-chunking-sev1.png)

**The evaluation across all six combinations**

![Evaluation table](screenshots/evaluation-table.png)

**The Runbook Search web page**

![Home page](screenshots/site-home.png)

**Passcode gate.** The passcode stays in the browser tab only

![Passcode](screenshots/site-passcode.png)

**Results with default, hierarchical and no chunking**

![Default chunking](screenshots/site-default.png)
![Hierarchical chunking](screenshots/site-hier.png)
![No chunking](screenshots/site-none.png)

**An off-topic question gets "No matching runbook", not an invented answer**

![Out of scope](screenshots/site-out-of-scope.png)

## Cost

The Knowledge Base used Amazon OpenSearch Serverless as its vector store. OpenSearch Serverless bills every hour a collection exists, even when idle, so I did the lab in one sitting: the collection ran for about 3 hours 20 minutes and cost $0.49, then everything was deleted and the deletion confirmed with the AWS CLI.

## What I'd change for production

- **A pay-per-use vector store:** a collection that bills while idle doesn't suit a tool used a few times a night
- **Always filter by year or status:** superseded runbooks should never reach an engineer or a model
- **A bigger test set:** more internal names and more questions phrased like Q2, run again after every change

## Note

The lab's scripts and website code are Cloudboosta's lab material, so this repo shares my results, analysis and screenshots rather than the code. All AWS resources were deleted after the lab.

## Skills

Amazon Bedrock Knowledge Bases · RAG · Chunking strategies · Hybrid search · Metadata filtering · Amazon OpenSearch Serverless · Retrieval evaluation · Cost control
