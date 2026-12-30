# Week 5: Vectors, Matrices, Embeddings & Sampling Math

> Month 2, Week 5 — 2027 Generative AI Engineer Roadmap  
> Day-by-day notebooks: [`week-05-math-vectors-and-embeddings/`](.) (`day1` → `day7`)

## TL;DR

- **Embeddings** are numeric vectors (`list[float]`) whose direction encodes meaning.
- Once vectors are **unit-normalized** (`v / ||v||_2`), **dot product equals cosine similarity**.
- **Matrix multiplication** follows `(m, k) @ (k, n) -> (m, n)` — the exact math behind transformer attention (`Q @ K^T / sqrt(d_k)`).
- **TF-IDF** builds sparse keyword vectors; pairing them with dense embeddings gives **hybrid search**.
- **Softmax + temperature / top-k / top-p** turn raw LLM logits into next-token probabilities.

---

## Mental Model: Compass Arrows

Think of embeddings as **arrows on a compass**. Two arrows pointing the same direction have **cosine similarity `≈ 1.0`** even if one sentence is 10× longer. Temperature acts like a **focus knob** on the softmax dial: low `T` points rigidly at the top arrow; high `T` spreads probability across more arrows.

---

## Cheat Sheet (Pure Python ↔ NumPy)

| Concept | Pure Python | NumPy Equivalent |
| :--- | :--- | :--- |
| **Dot product** | `sum(a*b for a,b in zip(x,y))` | `np.dot(x, y)` / `x @ y` |
| **L2 norm** | `math.sqrt(sum(a*a for a in x))` | `np.linalg.norm(x)` |
| **Unit normalize** | `[a/n for a in x]` | `x / np.linalg.norm(x)` |
| **Matrix mult** | nested sum over `zip(row, col)` | `A @ B` |
| **Transpose** | `[list(c) for c in zip(*M)]` | `M.T` |
| **Cosine sim** | `dot(a, b) / (norm(a)*norm(b))` | `(a @ b) / (norm(a)*norm(b))` |
| **Stable softmax** | `exp((z - max(z)) / T)` normalized | `scipy.special.softmax(z / T)` |

---

## Common Pitfalls

- **Raw `math.exp(z)` without subtracting `max(z)`** overflows on large logits (`OverflowError`).
- **Using L2 distance on unnormalized text vectors** unfairly penalizes longer documents.
- **Matrix shape mismatches:** inner dimensions `(m, k) @ (k, n)` must match.
- **Normalizing a zero vector** causes `ZeroDivisionError` — guard `if norm == 0`.

---

## 5 Interview Questions & Brief Answers

1. **When does dot product equal cosine similarity?** When both vectors are L2 unit-normalized (`||a|| = ||b|| = 1`).
2. **Why subtract `max(z)` inside softmax?** Prevents floating-point overflow without changing the output probabilities.
3. **What does `temperature=0` do?** Greedy decoding — always picks the single highest-logit token.
4. **Why does hybrid search beat pure vector search?** TF-IDF/BM25 nails exact IDs and rare terms; dense embeddings capture paraphrases and meaning.
5. **Why divide `Q @ K^T` by `sqrt(d_k)`?** Keeps dot-product variance from growing with dimension, preventing softmax saturation.

---

## Official Documentation

- [Python `math` Module](https://docs.python.org/3/library/math.html)
- [NumPy Quickstart](https://numpy.org/doc/stable/user/quickstart.html)
- [scikit-learn `TfidfVectorizer`](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html)
