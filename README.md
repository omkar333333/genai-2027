# genai-2027

6-month **Generative AI Engineer** roadmap (2027) — day-by-day hands-on Python notebooks, cheat sheets, and mini projects built from scratch using the Python standard library.

## Roadmap & Progress Tracker

| Week | Folder | Focus | Cheat Sheet | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Week 1** | [`week-01-python-basics/`](./week-01-python-basics) | Variables, Types, Operators, f-strings, Conditionals, Loops | [README](./week-01-python-basics/README.md) | Done |
| **Week 2** | [`week-02-data-structures-and-functions/`](./week-02-data-structures-and-functions) | Lists, Tuples, Sets, Dicts, Comprehensions, Functions | [README](./week-02-data-structures-and-functions/README.md) | Done |
| **Week 3** | [`week-03-files-errors-and-modules/`](./week-03-files-errors-and-modules) | File I/O, `pathlib`, JSON/JSONL/CSV, Exceptions, `venv`, `.env` | [README](./week-03-files-errors-and-modules/README.md) | Done |
| **Week 4** | [`week-04-oop-testing-apis-and-async/`](./week-04-oop-testing-apis-and-async) | OOP, `@dataclass`, Logging, `unittest`/`pytest`, REST APIs, `asyncio` | [README](./week-04-oop-testing-apis-and-async/README.md) | Done |
| **Week 5** | [`week-05-math-vectors-and-embeddings/`](./week-05-math-vectors-and-embeddings) | Vectors, Matrices, Cosine Similarity, TF-IDF, Softmax & Sampling | [README](./week-05-math-vectors-and-embeddings/README.md) | Done |
| **Week 6** | [`week-06-data-cleaning-and-eda/`](./week-06-data-cleaning-and-eda) | Tabular Data, Cleaning, IQR Outliers, Joins, Text/BPE, Stratified Splits | [README](./week-06-data-cleaning-and-eda/README.md) | Done |
| **Week 7** | [`week-07-prompt-engineering-and-llm-patterns/`](./week-07-prompt-engineering-and-llm-patterns) | Prompting, Structured Outputs, Guardrails, Streaming, Caching, A/B Eval | [README](./week-07-prompt-engineering-and-llm-patterns/README.md) | Done |

## Mini Projects Built
- **Week 1:** Menu-driven CLI Calculator & reproducible Number-Guessing Game (+ [all-in-one revision notebook](./week-01-python-basics/week1_all_in_one_revision.ipynb))
- **Week 2:** In-Memory Chat History Manager & Pre-RAG Keyword Search Engine
- **Week 3:** Persistent Chat Logger (`JSON` + `JSONL`) & Document Ingestion Pipeline (`SHA-256` dedup)
- **Week 4:** Mini Async LLM Client Wrapper (`429` retries + semaphore) & Tool-Calling Agent Loop
- **Week 5:** In-Memory `MiniVectorStore` & Next-Token Sampling Simulator
- **Week 6:** Eval Dataset Builder, IQR Outlier Report & Stratified `train.jsonl` / `eval.jsonl` Split
- **Week 7:** Prompt A/B Eval Harness (`valid_json_rate`, `accuracy`, `tokens`, `cost`)

## Quick Start
```bash
git clone https://github.com/omkar333333/genai-2027.git
cd genai-2027
```
Open any `.ipynb` file in VS Code or Jupyter and press `Shift + Enter`. All Week 1–7 notebooks run with Python 3.11+ standard library only — no extra installs required!
