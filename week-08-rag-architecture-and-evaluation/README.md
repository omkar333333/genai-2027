# Week 8: Simple & Proper RAG From Scratch

> Month 2, Week 8 — 2027 Generative AI Engineer Roadmap  
> All notebooks use **simple, beginner-friendly pure Python** (`for` loops, `list`, `dict`, `math`) — zero installs, zero API keys!

## 5-Step RAG Flow

```text
1. Load      ->  Read your documents
2. Split     ->  Break long text into clean chunks with IDs
3. Search    ->  Keyword (BM25) + Vector (Cosine) -> Hybrid RRF
4. Safety    ->  Skip bad docs + wrap sources in <source> tags
5. Verify    ->  Check citations [d1] and say "I don't know." if unsure
```

## Day-by-Day Notebooks

| Day | Notebook | What You Learn |
| :---: | :--- | :--- |
| **1** | [`day1_rag_architecture_and_chunking.ipynb`](./day1_rag_architecture_and_chunking.ipynb) | Split by word count (with overlap), split by sentences, save metadata |
| **2** | [`day2_sparse_retrieval_tfidf_and_bm25.ipynb`](./day2_sparse_retrieval_tfidf_and_bm25.ipynb) | Clean text, word-match search, TF-IDF, simple BM25 (stops spam!) |
| **3** | [`day3_dense_vector_search_and_embeddings.ipynb`](./day3_dense_vector_search_and_embeddings.ipynb) | Simple 4D topic vectors, cosine similarity, category pre-filter, JSON save/load |
| **4** | [`day4_hybrid_search_and_reranking.ipynb`](./day4_hybrid_search_and_reranking.ipynb) | Combine Keyword + Vector with RRF, title bonus rerank, remove duplicates |
| **5** | [`day5_grounded_generation_and_citations.ipynb`](./day5_grounded_generation_and_citations.ipynb) | Skip prompt-injection docs, `<source>` tags, check fake `[d99]` citations, grounding score |
| **6** | [`day6_rag_evaluation_and_debugging.ipynb`](./day6_rag_evaluation_and_debugging.ipynb) | `Hit@K`, `Recall@K`, `MRR`, compare Keyword vs Hybrid, debugging steps |
| **7** | [`day7_mini_projects.ipynb`](./day7_mini_projects.ipynb) | Mini Project: complete simple RAG pipeline + 5 `assert` tests |

## Quick Cheat Sheet

- **Chunking:** Keep sentences whole + add a little overlap + store `doc_id`.
- **BM25:** Rare words score higher; `k1` stops repeated-word spam; `b` fixes long junk docs.
- **Cosine:** `1.0` = same direction, `0.0` = unrelated.
- **RRF:** `1 / (60 + rank)` combines keyword and vector lists easily.
- **Safety:** Always check `[id]` citations and say `"I don't know."` when nothing matches.

## Links
- Previous week: [`../week-07-prompt-engineering-and-llm-patterns/`](../week-07-prompt-engineering-and-llm-patterns)
- Roadmap home: [`../README.md`](../README.md)
- Standalone repo: [`omkar333333/rag-from-scratch`](https://github.com/omkar333333/rag-from-scratch)
