# Advanced Retrievers (`06-RAG-ADVANCED-RETRIEVERS`)

This module covers four **advanced RAG retrieval patterns** that go beyond plain top-k similarity search. Each pattern includes both:
- a standard notebook using `langchain-classic`
- a **custom implementation** built purely on `langchain-core` + `pydantic` (so your pipeline keeps working even if `langchain-classic` is deprecated or removed).

---

## Quick Decision Guide: Which Retriever When?

| Problem You Are Solving | Retriever Pattern | Notebooks |
| :--- | :--- | :--- |
| Small chunks match accurately, but lack enough surrounding context for the LLM to answer well | **Parent Document Retriever** | [`parent_document_retriever.ipynb`](./notebooks/parent_document_retriever.ipynb) · [`custom_parent_document_retriever.ipynb`](./notebooks/custom_parent_document_retriever.ipynb) |
| Retrieved chunks are relevant overall, but packed with unrelated noise that wastes tokens and distracts the LLM | **Contextual Compression** | [`contextual_compression.ipynb`](./notebooks/contextual_compression.ipynb) · [`custom_contextual_compression.ipynb`](./notebooks/custom_contextual_compression.ipynb) |
| User questions mix meaning with exact rules (price `< 60000`, `year > 2005`, `director == "Nolan"`) | **Self-Query Retriever** | [`self_query.ipynb`](./notebooks/self_query.ipynb) · [`custom_self_query.ipynb`](./notebooks/custom_self_query.ipynb) |
| Users ask short, broad questions that miss documents across related sub-topics | **Multi-Query Retriever** | [`multi_query.ipynb`](./notebooks/multi_query.ipynb) · [`custom_multi_query.ipynb`](./notebooks/custom_multi_query.ipynb) |

---

## Golden Rules for Revision

### 1. Search on small chunks, answer with large ones *(Parent Document Retriever)*
- **Why:** Embedding accuracy drops as chunks get longer (too many ideas diluted into one vector), while LLMs still need full context to give complete answers.
- **Rule of thumb:** Decouple what you **index/search** (small child chunks) from what you **return to the LLM** (large parent chunks or full documents).

### 2. Clean the context, not just the search *(Contextual Compression)*
- **Why:** Vector search returns entire chunks, which means irrelevant sentences arrive alongside useful ones.
- **Rule of thumb:** Trim or filter retrieved chunks before passing them to the generator. When chaining compressors, run the **cheap step first** (e.g., an embedding similarity filter) and the **expensive step second** (an LLM extractor).

### 3. Enforce exact constraints with metadata filters *(Self-Query Retriever)*
- **Why:** Embeddings capture semantic similarity, not strict logic or math (`price < 60000`, `year >= 2005`, `rating > 8.5`).
- **Rule of thumb:** When queries include structured conditions, use an LLM to split the input into a **semantic search query** + **metadata filters** (plus an optional result `limit`), and translate those filters into your vector store's query syntax.

### 4. Don't force users to write better queries *(Multi-Query Retriever)*
- **Why:** Real users ask short, generic questions (*"How can I boost my health?"*), which sit between multiple sub-topics in embedding space and pull back only a narrow slice of your knowledge base.
- **Rule of thumb:** Let an LLM rewrite one broad question into several specific sub-queries, run retrieval for each, and **merge + deduplicate** the results for higher recall.

### 5. Remember that every LLM-assisted retriever costs latency and tokens
- **Why:** Query rewriting, self-query parsing, and LLM-based compression all add extra LLM calls before generation.
- **Rule of thumb:** Use LLM-assisted retrievers only where your data or user queries genuinely need them, and pick a model fast enough yet accurate enough for structured extraction/parsing.

### 6. Match `temperature` (and `reasoning_effort`) to the job
- **Deterministic extraction / parsing (`temperature=0.0`):** Use `0.0` when the LLM must extract exact metadata filters (`Self-Query`) or copy/trim relevant text (`Contextual Compression`).
- **Diverse query rewriting (`temperature ~ 0.2–0.3`):** Use a small non-zero temperature when you want varied phrasings of the same question (`Multi-Query`).
- **Reasoning-model note:** Newer reasoning-capable models (such as `gpt-6.1-terra`) reject custom `temperature` values while reasoning is active—pass `reasoning_effort="none"` whenever you set `temperature=0.0` or `0.3` for fast retrieval helper tasks.

---

## Folder Structure

```text
06-RAG-ADVANCED-RETRIEVERS/
├── notebooks/
│   ├── parent_document_retriever.ipynb
│   ├── custom_parent_document_retriever.ipynb
│   ├── contextual_compression.ipynb
│   ├── custom_contextual_compression.ipynb
│   ├── self_query.ipynb
│   ├── custom_self_query.ipynb
│   ├── multi_query.ipynb
│   └── custom_multi_query.ipynb
├── requirements.txt
└── README.md
```
