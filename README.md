# GlobalEdge Brokerage: No-Code RAG Market Intelligence Assistant

A proof-of-concept **Retrieval-Augmented Generation (RAG)** assistant built entirely in **n8n** using native nodes, with no custom code. Brokers ask plain-English questions before client calls and get answers grounded in news, stock prices and SEC filings, with sources cited. Every answer is scored automatically by an LLM-as-a-judge evaluation pipeline.

> Built for the UT Austin Postgraduate Program in AI & Data Analytics (Project 2, No-Code Track). GlobalEdge Brokerage is a fictional business case.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71) ![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991) ![Pinecone](https://img.shields.io/badge/Pinecone-vector%20DB-000000) ![No-Code](https://img.shields.io/badge/approach-no--code-2ea44f)

---

## The Business Problem

GlobalEdge operates in 12 countries, with ~400 brokers serving ~180K clients. Every morning, 60–80 news articles and SEC filings come out between 7:00 and 9:15 AM, and brokers have time to read only 15–20 of them (20–30%) before client calls. As a result:

- Recommendations come from memory, not from the latest information
- Brokers can't cite a source when a client pushes back
- Compliance problems are caught after the call, not before

## How We Solved It

| Problem | How the assistant fixes it |
|---|---|
| Too much to read before calls | Brokers ask one question and get a concise answer drawn from all of the news, prices and filings |
| No sourcing when a client challenges them | Every claim in an answer cites its source (outlet and date, or 10-Q section) |
| Compliance risk caught after the call | The assistant answers only from retrieved context, never gives buy/sell advice, and an automated judge flags weak answers (**Fail**) for human review *before* a client sees them |
| Hard to maintain | Built with native n8n nodes only, so operations staff can run it without engineers |

## The Solution

A two-phase RAG workflow in n8n:

```
PHASE 1: INGESTION
  News CSV ─┐
  Prices CSV ├─► Default Data Loader ─► Recursive Text Splitter ─► OpenAI Embeddings ─► Pinecone (insert)
  10-Q PDF  ─┘                          (1000 / 150 overlap)       (text-embedding-3-small)

PHASE 2: Q&A + EVALUATION
  Chat Trigger ─► Retrieval QA Chain ◄─ Vector Store Retriever (Top-K 4) ◄─ Pinecone
                  (gpt-4o-mini, temp 0.2)
        │
        ├─► Pinecone "Get Many" (same retrieved chunks)
        ▼
  Merge ─► LLM-as-a-Judge (gpt-4o-mini, temp 0) ─► Extract Metrics ─► n8n Data Table (evaluation_results)
```

### Data
| Source | Size |
|---|---|
| `global_news.csv` | 959 articles from 114 sources |
| `stock_price_details.csv` | 500 records across 23 tickers |
| `sec_filings_10q.pdf` | 126-page 10-Q filing |

### Key Design Decisions
| Component | Choice | Why |
|---|---|---|
| Chunking | Recursive Character Text Splitter, 1000 chars / 150 overlap | Each chunk stays on one idea, and sentences aren't cut off at the edges |
| Embeddings | OpenAI `text-embedding-3-small` (1536-dim) | Good retrieval quality at a fraction of the cost of `-large` |
| Vector store | Pinecone serverless, cosine | Fully managed, with a native n8n node |
| Retriever | Top-K = 4 | Enough context to use 2–3 sources without bloating the prompt |
| LLM | `gpt-4o-mini`, temp 0.2, max 500 tokens | Consistent, grounded answers at a per-query cost that works for 400 brokers |
| Guardrails (system prompt) | Answer only from context, cite every claim, say when context is insufficient, no buy/sell advice | Built around compliance |

### Evaluation (LLM-as-a-Judge)
A separate `gpt-4o-mini` call (temperature 0) scores each answer from 1 to 5 on four RAGAS-style metrics:

- **Relevance:** does the answer address the question?
- **Groundedness:** is every claim supported by the retrieved context?
- **Context precision:** how much of what was retrieved is actually relevant?
- **Context recall:** did retrieval find everything needed?

An answer gets a **Pass** if its average score is ≥ 3.5. Results are logged automatically to an n8n Data Table so configurations can be compared.

Five broker test questions were evaluated: Amazon sentiment vs. price, the Apple CEO transition, a Bitcoin rally, J.P. Morgan's S&P 500 target, and NVDA price vs. AI-rally news.

**Findings:** questions that draw on a single source (e.g. Amazon sentiment, Apple) scored 4–5 on relevance and groundedness. A question that needed news *and* price data together (NVDA) scored low (relevance 2, groundedness 1). With Top-K = 4 on one mixed index, retrieval sometimes favored one content type over the other, which motivated the tuning experiments below.

### Tuned RAG Experiments
| Config | Chunk / Overlap | Top-K | Temp | top_p | Max tokens | Best for |
|---|---|---|---|---|---|---|
| 1: Precision | 500 / 50 | 3 | 0.0 | 0.9 | 300 | Compliance and exact fact lookups |
| 2: Balanced (baseline) | 1000 / 150 | 4 | 0.2 | 1.0 | 500 | General broker questions |
| 3: Broad context | 1500 / 250 | 6 | 0.5 | 1.0 | 800 | Questions that combine news, prices and filings |

## Business Recommendations
- **Pilot** with a small group of brokers, then add a scheduled daily re-ingestion trigger
- **Route any Fail-verdict answer** to human compliance review before it's used with a client
- **Keep it no-code:** operations staff can maintain it without engineering support

## Challenges & How We Fixed Them
| # | Problem | Symptom | Root cause | Fix |
|---|---|---|---|---|
| 1 | **Index full of junk** | Answers referenced "csv" and file names instead of real news or filing content | Default Data Loader was set to **JSON**, so it embedded the file *metadata* instead of the file contents | Switched the loader to **Type = Binary** with **auto-detect MIME type**, re-ingested, and confirmed in the Pinecone dashboard that records contained real chunk text |
| 2 | **Duplicate chunks** | Retrieval returned the same passage several times, crowding out other relevant context | Each re-run of the ingestion trigger **appended** to the index instead of replacing it | **Clear or recreate the Pinecone index** before every fresh ingestion run |
| 3 | **Weak cross-source answers** | The NVDA price vs. news question scored relevance 2 and groundedness 1 | With Top-K = 4 on a single mixed index, retrieval favored one content type (news *or* prices), not both | Designed **3 tuned configurations**, including a broad-context setup (Top-K 6, 1500-char chunks) built for questions that span sources, and compared them with the same LLM-as-a-judge pipeline |
| 4 | **No objective quality signal** | No way to tell whether an answer was trustworthy before a broker used it | The baseline workflow only generated answers | Added an automated **LLM-as-a-judge** branch that scores every answer on four metrics, assigns a Pass/Fail verdict and logs it to a Data Table |

**Next step for #3:** split news, prices and filings into separate Pinecone namespaces (or tag chunks with metadata), so each query can pull a balanced mix of content types.

## Run It Yourself
1. Import [`workflow/globaledge_rag_workflow.json`](workflow/globaledge_rag_workflow.json) into n8n (**Workflows → Import from File**).
2. Add your **OpenAI** and **Pinecone** credentials. The file contains `REPLACE_WITH_*_CRED_ID` placeholders, not real keys.
3. Create a Pinecone index named `globaledge-rag-poc` (1536 dimensions, cosine).
4. Upload your data files and update the paths in the three **Read/Write File** nodes.
5. Create an n8n Data Table named `evaluation_results`.
6. Run the **Manual Trigger** to ingest, then ask questions in the **Chat** panel.

See [`docs/design.md`](docs/design.md) for the full node-by-node configuration.

## Skills Demonstrated
RAG architecture · vector databases · embeddings and chunking strategy · prompt engineering with guardrails · LLM evaluation (LLM-as-a-judge, RAGAS-style metrics) · hyperparameter tuning · no-code automation (n8n) · translating business problems into AI solutions

---
**Author:** Caden Gerig
