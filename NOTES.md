
# Engineering Notes — DjangoDesk

## D03 — PostgreSQL

### 1. Migration verification

Commands used:

```powershell
uv run alembic downgrade -1
uv run alembic current
uv run alembic upgrade head
uv run alembic history
```

Paste the actual terminal output here.

Current migration head: `22cdb59bd522`

### 2. Loader idempotency

First run:

```text
records=5 inserted=5 updated=0 unchanged=0
```

Second run:

```text
records=5 inserted=0 updated=0 unchanged=5
```

The second run did not insert duplicate records. This confirms idempotency.

**Data note:** The available `data/sample_records.json` contains 5 records. The task mentions 20 records, but the other 15 were not available in the provided project data.

### 3. PostgreSQL GIN index — EXPLAIN ANALYZE

Query:

```sql
EXPLAIN ANALYZE
SELECT id, title
FROM documents
WHERE metadata @> CAST(:f AS jsonb);
```

Filter:

```json
{"page": "ref/models/querysets"}
```

Normal query plan:

```text
Seq Scan on documents  (cost=0.00..11.00 rows=1 width=36) (actual time=0.012..0.014 rows=3.00 loops=1)
  Filter: (metadata @> '{"page": "ref/models/querysets"}'::jsonb)
  Rows Removed by Filter: 2
  Buffers: shared hit=1
Planning:
  Buffers: shared hit=148 read=1
Planning Time: 1.255 ms
Execution Time: 0.036 ms
```

With sequential scans disabled:

```text
Bitmap Heap Scan on documents  (cost=12.81..16.82 rows=1 width=36) (actual time=0.851..0.853 rows=3.00 loops=1)
  Recheck Cond: (metadata @> '{"page": "ref/models/querysets"}'::jsonb)
  Heap Blocks: exact=1
  Buffers: shared hit=3 read=1
  ->  Bitmap Index Scan on ix_documents_metadata_gin  (cost=0.00..12.81 rows=1 width=0) (actual time=0.819..0.819 rows=4.00 loops=1)
        Index Cond: (metadata @> '{"page": "ref/models/querysets"}'::jsonb)
        Index Searches: 1
        Buffers: shared hit=2 read=1
Planning:
  Buffers: shared hit=1
Planning Time: 0.092 ms
Execution Time: 0.898 ms
```

### 4. Why did PostgreSQL choose a Seq Scan?

The table contains only 5 documents. Scanning a small table is cheaper than accessing an index.

### 5. When would PostgreSQL use the GIN index?

When the table becomes larger and the query planner estimates that using the GIN index is cheaper than scanning the entire table.


## D05 — CI/CD, deployment and rollback

### Deployment
- Application deployed to Render: https://djangodesk-iagt.onrender.com
- Health endpoint: `/health`
- Health check returned HTTP 200.
- GitHub Actions CI/CD workflows configured.

### Rollback procedure
If a deployment fails:
1. Identify the last working deployment on Render.
2. Open Render Dashboard → Service → Deploys.
3. Select the previous successful deployment.
4. Roll back to that deployment.
5. Verify `/health` returns HTTP 200.

### Rollback drill — completed

Performed a rollback and roll-forward drill on Render on November 25, 2026.

| Action | Commit SHA | Time (IST) | Result |
|---|---|---|---|
| Original live deployment (Day 7) | `5136cba` | Before 12:17 PM | Live |
| Rollback to Day 6 | `292a9c4` | 12:17:14 PM | Deploy succeeded |
| Roll-forward to Day 7 | `5136cba` | 12:19:13 PM | Deploy succeeded |

#### Rollback verification

- Rollback triggered manually through the Render Dashboard.
- Previous Day 6 deployment became Live.
- `/health` endpoint was checked after rollback.
- Health response returned `status: ok`.
- Application: `djangodesk`
- Environment: `production`

#### Roll-forward verification

- Latest deployment triggered manually through Render Dashboard.
- Restored commit: `5136cba`.
- Deployment status: Deploy succeeded — Live.
- Deployment duration: 50.3 seconds.
- Day 7 version was restored successfully.

#### Result

Rollback to the previous deployment and roll-forward to the latest deployment were both completed successfully.

### Lead time
Lead time was not formally measured during Week 1.

### Smoke test
The deployed application was tested successfully:
- Endpoint: `/health`
- HTTP status: 200
- Application: djangodesk
- Version: dev


## D06 · Collecting the corpus

- Start target: Docs for the current LTS (about 800 pages)
- Collected today: ___ files, ___ pages, ___ MB (from DATASET.md)
- Doors used: URL list / Git repository / sitemap / by hand (keep the ones I used)

### Licence check

| Source | Licence or terms, in my words | May I show full text in answers? |
|---|---|---|
| | | |

### robots.txt

- Site: ________ . Its robots.txt says (2 lines): ________
- Was anything blocked for my bot? What did I do about it?

### Kill and resume

- Run 1: I pressed Ctrl+C after ___ files
- Run 2: downloaded=___ skipped=___
- Run 3: downloaded=0 skipped=___

### Capacity (from docs/CAPACITY.md)

- Tokens per page, measured: ___
- Full corpus: ___ M tokens, ___ chunks, embedding about Rs ___, vectors ___ MB
- The number that surprised me most, and why (2 lines):

### One thing that went wrong today, and how I fixed it

## D07 - Parsing and storing the corpus

### Parsing results

- Files processed: 20
- Successfully parsed: 20
- Failed: 0
- Skipped: 0
- Pages/chunks stored: 3305
- Parser unit tests: 16 passed, 0 failed

### Parser implementation

- PDF: PyMuPDF text extraction, source page numbers, font-based heading detection.
- HTML: Trafilatura extraction with table support.
- Text, Markdown, RST and code files: text cleanup, heading detection and chunking.
- Chunk size: approximately 3000 characters.
- Heading hierarchy: headings are stored with parsed pages.

### Parser comparison: ten complex Django HTML pages

I compared the current Trafilatura extraction (`include_tables=True`) with lxml text extraction scoped to each page's `<main id="main-content">`. These are all ten official-docs HTML pages in the local corpus, including its longest and most code-heavy pages. The figures below are extracted characters / chunks. Code coverage is the percentage of distinct tokens found in the page's `<pre>` and `<code>` blocks that also occur in the extracted text.

| Django docs page | Trafilatura chars / chunks | lxml chars / chunks | Code token types retained (Trafilatura / lxml) |
|---|---:|---:|---:|
| cache | 50,899 / 19 | 50,430 / 17 | 100% / 100% |
| default | 43,810 / 24 | 54,719 / 19 | 83% / 100% |
| deployment | 1,351 / 1 | 2,327 / 1 | 43% / 100% |
| forms | 27,268 / 17 | 28,741 / 10 | 97% / 100% |
| http | 740 / 1 | 449 / 1 | 100% / 100% |
| models | 49,390 / 29 | 51,004 / 18 | 96% / 100% |
| queries | 50,509 / 22 | 62,637 / 21 | 93% / 100% |
| settings | 88,469 / 31 | 103,349 / 35 | 94% / 100% |
| testing | 1,467 / 1 | 1,777 / 1 | 100% / 100% |
| tutorial01 | 9,519 / 4 | 9,709 / 4 | 100% / 100% |

**Result:** lxml retained every measured code-token type in these pages; Trafilatura retained 91% on average, with the largest loss on the short deployment page. Trafilatura generally returned less text than lxml, which can reduce navigation or layout noise. This is a text/code comparison, not a full accuracy score. None of the ten pages has a literal HTML `<table>`, so this sample does not establish table preservation; `include_tables=True` remains enabled in the production HTML parser.

### Bug found and fixed

The HTML parser was receiving HTML content instead of the file path. This caused a FileNotFoundError because the HTML content was interpreted as a filename.

Fixed the HTML parsing call to pass the file path to parse_html().

### Database verification

- Documents: 20
- Pages: 3305
- Parse failures: 0
- Duplicate page records: 0

### Idempotency test

Ran the corpus parser again on the same 20 files. Existing documents and pages were updated instead of duplicated. Verified zero duplicate page records.

### Issue during verification

One run encountered a temporary PostgreSQL connection interruption while processing the PDF. The database connection was checked, and the parser was retried successfully. The final run processed all 20 files with zero failures.

### What I learned

- Parsing is different for PDFs, HTML and plain-text documents.
- HTML content must be passed correctly to the parser.
- Heading paths help preserve document structure.
- Idempotent database storage prevents duplicate records when ingestion is rerun.
- Parse failures should be recorded so failed files can be retried.

### D08 · LLM gateway

#### Models and first-question latency

- Primary model observed in the successful streamed `ask.py` response: Gemini `gemini-3.6-flash` (the local `.env` sets `LLM_PRIMARY_MODEL=gemini-3.6-flash`; the code default is `gemini-3.8-flash`. Render may differ.
- Fallback configured in this checkout: Groq `openai/gpt-oss-20b`.
- Laptop, first question: ___ s; input/output tokens ___ / ___; estimated cost Rs ___; cold start included: ___
- Awake live URL (`https://djangodesk.onrender.com`), first question: ___ s; input/output tokens ___ / ___; estimated cost Rs ___; checked at ___ IST

#### English and Tamil token comparison

Use the same question and prompt on both runs; fill in values from `/v1/chat` or its `done` SSE event.

| Language | Question | Input tokens | Output tokens | Cost (INR) | Latency (ms) |
|---|---|---:|---:|---:|---:|
| English | ___ | ___ | ___ | ___ | ___ |
| Tamil | ___ | ___ | ___ | ___ | ___ |

#### Answers without documents

- Question 6: ___
- Invented or incorrect detail observed: ___
- Off-topic question: declined / answered; observed response: ___

#### Fallback and circuit breaker

- Fallback observed: ___ (configured fallback: Groq `openai/gpt-oss-20b`; usage currently reports 4 fallback calls).
- Circuit breaker: ___ (threshold is 3 consecutive provider failures; cooldown is 30 seconds; after cooldown one probe is allowed).

#### Usage bill

Verified directly against `public.llm_calls` for 2026-11-25: 15 model-call rows, 5 errors, 4 fallback rows, 2,033 input tokens, 1,693 output tokens, and 10 distinct request IDs with an `ok` row. The stored total is Rs 0.0325 (Rs 0.00325 per answered request), but this undercounts the bill: all six successful `gemini-3.6-flash` rows have zero cost because the model was missing from the price map. They used 1,073 input and 793 output tokens. At Google standard paid-tier rates through 2026-12-31 ($0.75/$3.75 per million tokens), the missing estimate is about Rs 0.358957; corrected total is about Rs 0.391448, or Rs 0.03914 per answered request. The gateway price map now includes `gemini-3.6-flash`; this code change affects new calls only. Existing rows remain underpriced until deliberately recalculated. This is a list-price estimate, not a provider invoice.

#### One thing that went wrong today, and how I fixed it

The Neon SQL Editor initially reported that `llm_calls` did not exist. I manually created the table and set `alembic_version` to `d60bed8b2c83`; `uv run alembic current` now reports `d60bed8b2c83 (head)` for the local configured `DATABASE_URL`. Still verify the SQL Editor is on the same Neon project, branch, database, and schema as the application: the local Alembic result alone does not prove the Render process uses that same target. Compare the table definition and indexes with the migration before relying on manually created schema.

## D09 · Prompt versions compared

<!-- prompts:start -->

| Prompt version | Correct | Accuracy | Invalid replies | Avg tokens in |
|---|---|---|---|---|
| classify_v1 | 16/20 | 80% | 0 | 61 |
| classify_v2 | 18/20 | 90% | 0 | 268 |
| classify_v3 | 19/20 | 95% | 0 | 395 |
| classify_v4 | 20/20 | 100% | 0 | 282 |

<!-- prompts:end -->
Version 4 copies version 2 and clarifies that personal questions include the current status of a user's DjangoDesk account, order, or deployment. It scored 20/20 on this test set (version 2 scored 18/20). Version 3's TODO examples were replaced with real examples; it scored 19/20, missing the password-reset email question (line 11, expected personal, got docs). The comparison made 20 new model calls for v3; v1, v2, and v4 results came from cache.


### D09 · Prompts and structured output

- My best router prompt: classify_v4 with 20 / 20
- What I changed in v4, and what happened to the score: Copied v2 and clarified that personal questions include the current status of a user's DjangoDesk account, order, or deployment. Score increased from 18/20 (v2) to 20/20 (v4) on this test set.
- The question my best version still gets wrong (line, wanted, got), and why I think so: None on this 20-question run; v4 had no misses. This small test set does not guarantee perfect results on new questions.
- A label in my test set that I changed after seeing the results (or "none"): none.
- Input tokens per question: v1 61, best version 282. Is the extra accuracy worth it? On this test set, yes: accuracy rose from 80% to 100% for 221 more input tokens per question. I should check more questions before assuming the gain will generalize.

### My contract (DocMeta)

- Fields I kept from my project card: The project card is not present in this repo, so I cannot verify its exact field list. The current contract includes doc_kind, year, language, summary, topics, page, topic, django_version, api_name, and orm_method.
- Fields I deleted, and why they make no sense per document: No deleted fields are recorded in the repo, so I have no evidence to name any.
- The field I tightened, and how: topics must contain 1–6 short values; values are lowercased and duplicates removed. Short string values are trimmed and limited to 80 characters.

### Extraction run

- Prompt version: extract_v1 ? **20 ok, 0 repaired, 0 failed of 20 parsed Django documents** (10 HTML, 1 PDF, 9 text documents in Neon).
- Not finished? Why, and how many are left: Finished; 20 of 20 parsed documents have extraction metadata, with 0 remaining.
- Most common failure reason, and what I did about it: No document extraction failures. Provider quota/rate-limit errors interrupted early attempts; extraction resumed at 3 documents/minute with a 2,500-character input limit and completed.
- A record that was valid but wrong (document, field, what it said, what is true): Not manually audited yet.
- Cost recorded for successful extraction calls: Rs 0.842907 total (about Rs 0.0421 per parsed document); 41,459 input and 19,211 output tokens. The provider also logged 22 failed call attempts with no recorded cost.

### One thing that went wrong today, and how I fixed it

Neon initially contained 20 sample records and no parsed Django documents, so extraction correctly found nothing to process. I parsed the first 20 corpus manifest entries (20 documents) into Neon, then ran extraction. Provider quotas interrupted the first attempts; lowering the rate and input size let the resumable run finish all 20 documents. I also replaced the TODO examples in classify_v3 and reran the prompt comparison.


### D10 · Queue and worker

- First run (from `docs/INGEST_REPORT.md`): 20 requested, 20 ok, 0 failed, 2.7 minutes. The report combines done and skipped, so that run's split was not recorded.
- Verified recovery run: 20 queued, 882.5 s to finish (includes worker restart/retries); done 20, skipped 0, failed 0.
- Pace: 44.1 s per document over the recovery run (INGEST_RPM = 12 model calls/minute, INGEST_CONCURRENCY = 2).

### Kill test

- Queued: 20. At the kill: queued 18, running 2, done 0, failed 0.
- After the new worker: done 20 + skipped 0 + failed 0 = 20.
- Documents in the local database: 40; different ids: 40.
- The interrupted items came back about 50 s after the kill, when Compose had restarted the worker and its startup hook requeued open items.
- Why nothing was doubled: each document is keyed by its content hash, and reruns safely reuse that identity.

### Dead-letter list

| Stage (parse / extract / download / gave up) | Items | What I did |
|---|---:|---|
| None in the verified recovery job | 0 | No failed items; dead-letter list was empty. |

### Live ingestion

- DjangoDesk on Render (`https://djangodesk-iagt.onrender.com`): 4 of 5 completed at last check (0 done, 4 skipped, 1 still running), 0 failed. The 4 skipped items were already ingested; the fifth was still running, so this is not a final count.
- A request without the token gets status 401.

### Week 2 against Monday's estimate

- docs/CAPACITY.md said: 5,425 pages, 2,869,734 estimated tokens. docs/INGEST_REPORT.md says: 3,311 pages, 1,480,592 estimated tokens.
- The report is lower by 2,114 pages and 1,389,142 tokens because it covers the ingested set (21 documents in that report), while the capacity estimate uses the larger 793-file start corpus.

### One thing that went wrong today, and how I fixed it

The large PDF item timed out twice while waiting for the shared 12 RPM pacing slot; the worker's per-job timeout is 60 seconds. Restarting the worker requeued the open item, and the job eventually finished with all 20 items done and no duplicates (882.5 seconds total).

## D11 · Chunking: two strategies

<!-- chunks:start -->
| | fixed | structure |
|---|---|---|
| Documents | 11 | 11 |
| Chunks | 4,343 | 5,955 |
| Parents (bigger context) | 0 | 1,393 |
| Tokens in all chunks | 1,724,345 | 1,469,544 |
| Smallest | 167 | 1 |
| 10% are below | 395 | 42 |
| Median | 398 | 268 |
| 90% are below | 399 | 395 |
| Largest | 400 | 770 |
| Tiny (under 20 tokens) | 0 | 264 |
| Over the limit | 0 | 332 |
| Exact duplicates | 0 | 39 |
| Document with most chunks | Django Full Documentation (94%) | Django Full Documentation (95%) |
| of kind `code` | 0 | 177 |
| of kind `list` | 0 | 202 |
| of kind `text` | 4,343 | 5,576 |

Chunk limit: 400 tokens. Histogram (tokens: chunks):

```
fixed
       0-49                                0
      50-99                                0
    100-199                                2
    200-299                                5
    300-399 ############################## 4335
    400-599                                1
    600-999                                0
      1000+                                0
structure
       0-49 #########                      704
      50-99 #########                      699
    100-199 #############                  1015
    200-299 ##########                     772
    300-399 ############################## 2405
    400-599 ####                           281
    600-999 #                              79
      1000+                                0
```
<!-- chunks:end -->

### D11 · My decision

Spot checks (5 per strategy, seed 11). For each: could it answer a question on its own?

| # | Strategy | Document, page | Tokens | Makes sense alone? | Problem (cut table, mid-sentence, no section…) |
|---|---|---|---:|---|---|
| 1 | structure | Django Full Documentation, 1902 | 72 | No | Code fragment crosses into a new chapter; no section heading. |
| 2 | structure | Django Full Documentation, 1905 | 322 | Partly | Starts mid-example and mixes a date truncation reference with console output. |
| 3 | structure | Django Full Documentation, 1978 | 341 | No | Oracle settings list starts without its section and ends mid-reference. |
| 4 | structure | Django Full Documentation, 2190 | 172 | No | Isolated URLconf code fragment with no section context. |
| 5 | structure | Django Full Documentation, 2424 | 404 | Partly | Historical security notes start mid-list and cut off during a bullet. |
| 6 | fixed | Django Full Documentation, 1201 | 398 | Partly | SQL example is useful, but the chunk begins with unrelated GIS text and cuts off mid-sentence. |
| 7 | fixed | Django Full Documentation, 2815 | 399 | No | Starts in a continuation and cuts off an instruction before its explanation. |
| 8 | fixed | Django Full Documentation, 2818 | 399 | Partly | Release note starts mid-sentence; the later sections are readable but unrelated. |
| 9 | fixed | Django Full Documentation, 2917 | 398 | Partly | Lint instructions are clear, but unrelated link-check material follows and it ends at a warning. |
| 10 | fixed | Database Queries, 6 | 398 | Yes | Explains same-related-object versus separate-related-object filtering; the example continues beyond the chunk. |

- The chunk that holds the answer to my question 1 ("What is the difference between select_related and prefetch_related?"): structure chunk **8143** (page **1796**), fixed chunk **14940** (page **1796**). I would rather show the model the **fixed** chunk: it explains that `select_related` uses a SQL join for single-valued relations, while `prefetch_related` fetches separately and joins in Python for broader relation types.
- I chose the **fixed** strategy because row **10** is understandable on its own, and the spot checks showed fixed chunks stayed close to the 400-token limit (median 398, none over 400), while structure had 264 tiny chunks and 332 over the limit.
- Chunk size: **400 tokens**, because the sampled answer fits at that size and the fixed chunks cluster tightly around the limit.

## D12 · Embedding models compared

<!-- embeddings:start -->
| Model @ size | Hit@5 | MRR | Vectors | MB | ms per question | Best score: answerable (median) | unanswerable (max) |
|---|---|---|---|---|---|---|---|
| gemini-embedding-001 @ 768 | 0% | 0.02 | 237 | 0.7 | 176 | 0.68 | 0.58 |
| gemini-embedding-2 @ 768 | 11% | 0.06 | 237 | 0.7 | 137 | 0.70 | 0.63 |

Rank of the first right chunk for every question (- = not in the top 20):

| # | Question | gemini-embedding-001 @ 768 | gemini-embedding-2 @ 768 |
|---|---|---|---|
| 1 | What is the difference between select_related and prefetch_related? | 17 | 6 |
| 2 | How does Django protect against CSRF? | - | - |
| 3 | What does QuerySet.only() do? | - | 8 |
| 4 | Our order list admin page shows customer name, product names and total | - | - |
| 5 | Compare F expressions and Python-side updates for incrementing a count | - | - |
| 6 | When should I use db_index=True versus a composite index in Meta.index | - | - |
| 7 | How does the ORM protect against SQL injection, and when is raw() unsa | 9 | 4 |
| 8 | When should I use iterator() on a large queryset? | - | - |
| 9 | How do I count related objects per row without N+1 queries? | - | - |
<!-- embeddings:end -->

### D12 · Embeddings

- First full run: 4,343 chunk texts total (4,311 remaining after the 32-text probe); it reached 960/4,311 before HTTP 429. About 64 requests were attempted (60 successful 16-text batches plus 4 retries); elapsed minutes were not reported because the run stopped early.
- Second run/cache check: gemini-embedding-001 embedded=0 corpus requests=0 (chunk cache hit). The comparison still sent query embeddings; it embedded 237 corpus chunks for gemini-embedding-2.
- I chose gemini-embedding-2 at 768 numbers because it scored better: hit@5 11% against 0% for gemini-embedding-001, with lower question latency (137 ms vs 176 ms). Overall retrieval is still weak: 1 of 9 answerable questions was correct in the top five.
- A question both models got wrong: “How does Django protect against CSRF?” The retrieved chunks were about settings and forms; the indexed corpus lacked a useful CSRF passage, so corpus coverage is the likely cause.
- Best score of unanswerable question 6: 0.633 (gemini-embedding-2). Lowest best score of an answerable one: 0.634 (question 4, gemini-embedding-2).

### One thing that went wrong today, and how I fixed it

The first embedding run exceeded Gemini’s quota (HTTP 429) because the full-documentation PDF had added 3,095 pages and 11,098 chunks. I removed that PDF’s database content and narrowed the active manifest and source list. The active corpus now has 237 fixed-strategy chunk texts. The failed run’s elapsed time was not captured.


### D12 · Stretch tasks

- Strategy comparison: `embed_corpus.py --strategy fixed` reported 237 fixed chunk texts, all cached, `embedded=0`, `requests=0`. The saved fixed retrieval result is hit@5 0% for gemini-embedding-001 and 11% for gemini-embedding-2. The structure run reached 240/278 document vectors for gemini-embedding-001, then hit HTTP 429; gemini-embedding-2 structure vectors and retrieval scores were not completed. I cannot conclude whether fixed beat structure. The temporary strategy override was restored; `.env` remains `CHUNK_STRATEGY=fixed`.
- Best top score per question (maximum across the two models): Q1 0.702; Q2 0.720; Q3 0.762; Q4 0.634; Q5 0.744; Q6 (unanswerable) 0.633; Q7 0.665; Q8 0.648; Q9 0.723; Q10 0.678. A provisional refusal line is 0.6335, between Q6 and the lowest answerable score (Q4, 0.634). The margin is only 0.001 and the scores are rounded, so this is not a robust threshold yet.
- Added Tamil Q1 to `eval/retrieval_set.jsonl` with the same expected document and page. Its Gemini comparison remains pending because of the 429 quota error.
- The supplied cosine command returns 0.866, not 1.0, because `fee for late payment` contains the extra word `for`. With the same words reordered (`fee for late payment` / `payment late for fee`), the fake vectors have cosine 1.0: it hashes a bag of words and ignores order. A real embedding model can account for word order and context, so its cosine need not be 1.0.
