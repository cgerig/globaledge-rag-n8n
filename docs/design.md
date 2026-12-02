# Node-by-Node Design

## Phase 1: Ingestion
| Node | Type | Key settings |
|---|---|---|
| Manual Trigger | `manualTrigger` | Starts ingestion |
| Load News Articles (CSV) | `readWriteFile` | `/data/global_news.csv` |
| Load Stock Prices (CSV) | `readWriteFile` | `/data/stock_price_details.csv` |
| Load SEC Filing (PDF) | `readWriteFile` | `/data/sec_filings_10q.pdf` |
| Default Data Loader | `documentDefaultDataLoader` | Data type **Binary**, custom text splitting |
| Recursive Character Text Splitter | `textSplitterRecursiveCharacterTextSplitter` | chunkSize 1000, overlap 150 |
| Embeddings OpenAI | `embeddingsOpenAi` | `text-embedding-3-small` |
| Pinecone Vector Store: Insert | `vectorStorePinecone` | mode `insert`, index `globaledge-rag-poc` |

## Phase 2: Question Answering
| Node | Type | Key settings |
|---|---|---|
| Chat Trigger | `chatTrigger` | Broker enters a question |
| Question and Answer Chain | `chainRetrievalQa` | Custom system prompt (below) |
| OpenAI Chat Model | `lmChatOpenAi` | `gpt-4o-mini`, temp 0.2, top_p 1, max 500 tokens |
| Vector Store Retriever | `retrieverVectorStore` | topK 4 |
| Pinecone Vector Store: Retriever | `vectorStorePinecone` | mode `retrieve` |

### System prompt rules
1. Answer only from the retrieved context; don't use outside knowledge.
2. Cite every factual claim, e.g. `(Source: Reuters, 2026-04-21)` or `(Source: 10-Q Filing, Risk Factors)`.
3. Say explicitly when the context isn't enough to answer.
4. Keep it concise and ready for a client call: the direct answer first, then 2–3 sourced supporting facts.
5. Never give explicit buy/sell advice; present findings as information the broker can discuss with the client.

## Phase 2: Evaluation
| Node | Type | Key settings |
|---|---|---|
| Pinecone Vector Store: Get Many (Eval) | `vectorStorePinecone` | mode `load`, topK 4, same question, so the judge sees the same chunks |
| Merge Answer + Chunks | `merge` | Combine by position |
| LLM as a Judge | `openAi` (Message a Model) | `gpt-4o-mini`, temp 0, returns JSON scores |
| Extract Evaluation Metrics | `set` | Maps question, answer, 4 scores and verdict |
| Log Evaluation Results | `dataTable` | Inserts a row into `evaluation_results` |

### Judge output schema
```json
{"relevance": 1-5, "groundedness": 1-5, "context_precision": 1-5, "context_recall": 1-5, "verdict": "Pass|Fail"}
```
The verdict is **Pass** when the average of the four scores is ≥ 3.5.

## Why a separate judge call?
Evaluation runs as its own OpenAI call at temperature 0, separate from the answering chain. That keeps the model from grading its own output in the same context and makes the scores repeatable.
