# Grounded Answers: RAG that admits when the answer isn't there (n8n + Ollama + Gemini)

![Workflow](workflow.png)

An n8n workflow that answers questions **only** from a source document, cites the passage it used, and replies **"Not found in the documents."** when the document doesn't cover the question.

Source document: IRS Publication 583, *Starting a Business and Keeping Records* (a U.S. government publication).

## How it works

```
U## Update (Dec 16, 2026): Reranking

Added Cohere reranking (rerank-v3.5) to retrieval: retrieve 15 chunks, rerank against the question, keep the top 5.

| Measure | Before | After |
|---|---|---|
| Eval score | 10/10 | 10/10 |
| Negative control (planted wrong answer) | Caught | Caught |
| Runtime | ~3 min | ~6 min |

Reranking held accuracy. The runtime increase came from a 429 rate limit on the Cohere trial key. Next step: a harder test set where the right passage is buried, to measure what reranking adds.Upload form → Default Data Loader (PDF, recursive splitter 1500/200) → Simple Vector Store (insert, key: pub583)
                                                                          ↑ Embeddings: Ollama nomic-embed-text (local)

Chat trigger → AI Agent (Gemini flash-lite) → Tool: pub583_search (Simple Vector Store, retrieve, top 8)
                                                    ↑ Embeddings: Ollama nomic-embed-text (local)
```

**Ingestion.** The PDF is split into 91 chunks of about 1,500 characters with 200 overlap, embedded locally with Ollama, and stored in an in-memory vector store.

**Answering.** An AI agent must call the search tool before answering. Its system message enforces the rules:

- Answer only from what the tool returns; no outside knowledge, no guessing.
- If the results don't contain the answer, reply exactly: "Not found in the documents."
- End every answer with `Source:` and a short supporting quote.

Embeddings run on the local machine, so document text is embedded without leaving it.

## Evaluation

A fixed set of 10 questions: 7 the publication answers, 3 it doesn't.

| Result | Count |
|---|---|
| Answered correctly, with a real source quote | 6 of 7 |
| Partial (grounded and cited, but answered a neighboring question) | 1 of 7 |
| Correctly refused ("Not found in the documents.") | 3 of 3 |
| Made-up answers | **0** |

The partial: *"When do I need an EIN?"* returned a correct, cited passage about **when to apply** rather than **who needs one**. Retrieval found a nearby passage instead of the exact one. The answer stayed grounded; it just answered the wrong question. Next fix: query rewriting or reranking.

## What testing caught

Early on, every question came back "Not found," even ones the document clearly covers. The search was returning the **first chunks of the PDF in page order, no matter the question**. I ruled things out one at a time:

1. **Ingestion.** 91 chunks; the whole document loaded. Not it.
2. **Chunk size and result limit.** Larger chunks, more results. No change.
3. **Embedding model mismatch.** Both sides used the same model. Not it.
4. **Embedding provider.** Switched from a cloud embedding model to local Ollama (`nomic-embed-text`). No change.
5. **Stale data.** Restarted with a clean store. No change.
6. **Isolated the store with a direct test.** A standalone "Get Many" query returned the right section (lines 1072–1105, similarity 0.7). The store worked.

That isolated the fault to the **agent's tool connection**. Rebuilding the tool node fixed retrieval, and answers came back grounded and cited.

The grounding rule earned its keep throughout. While retrieval was broken, the agent refused instead of inventing answers.

## Run it yourself

1. Install [Ollama](https://ollama.com) and run `ollama pull nomic-embed-text`.
2. Install Node.js, run `npx n8n`, and open `http://localhost:5678`.
3. Import the workflow JSON from this repo.
4. Create an **Ollama** credential with Base URL `http://127.0.0.1:11434` (on some Windows setups `localhost` won't connect).
5. Add your own **Google Gemini** credential for the chat model. No keys are included in this repo.
6. Download Publication 583 from irs.gov, run the upload form, then open the chat.

Note: the vector store lives in memory. After restarting n8n, upload the PDF again.

## Next steps

- Query rewriting or reranking to fix the partial
- A persistent vector store
- Run the 10-question set automatically on every change

---

Built by **Malu Omeonga Jr.**, founder of EchoWorks AI. I build AI systems that show their work: answers grounded in sources, honest about what they don't know.
