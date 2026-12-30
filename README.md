# genai-2027

6-month **Generative AI Engineer** roadmap (2027) — day-by-day hands-on Python notebooks, cheat sheets, and mini projects built from scratch using the Python standard library.

## Progress Tracker

| Week | Topics | Notebooks | Cheat Sheet | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Week 1** | Python Basics: Variables, Types, Operators, f-strings, Conditionals, Loops | [`week1/`](./week1) | [week1_python_basics.md](./week1_python_basics.md) | Done |
| **Week 2** | Data Structures (`list`, `tuple`, `set`, `dict`), Comprehensions, Functions | [`week2/`](./week2) | [week2_data_structures_and_functions.md](./week2_data_structures_and_functions.md) | Done |
| **Week 3** | File I/O, `pathlib`, JSON/JSONL/CSV, Exceptions, Backoff, Stdlib, `venv` & `.env` | [`week3/`](./week3) | [week3_files_errors_and_modules.md](./week3_files_errors_and_modules.md) | Done |
| **Week 4** | OOP, `@dataclass`, Logging, Unit Testing (`unittest`/`pytest`), REST APIs, `asyncio` | [`week4/`](./week4) | [week4_oop_testing_apis_async.md](./week4_oop_testing_apis_async.md) | Done |
| **Week 5** | Vectors, Matrices, Cosine Similarity, TF-IDF, Softmax, Temperature & Sampling | [`week5/`](./week5) | [week5_math_and_embeddings.md](./week5_math_and_embeddings.md) | Done |
| **Week 6** | Tabular Data, Cleaning, IQR Outliers, Joins/GroupBy, Text/BPE, Stratified Splits | [`week6/`](./week6) | [week6_data_and_eda.md](./week6_data_and_eda.md) | Done |
| **Week 7** | Prompt Engineering, Structured Outputs, Guardrails, Streaming, Caching, A/B Eval | [`week7/`](./week7) | [week7_prompting_and_llm_patterns.md](./week7_prompting_and_llm_patterns.md) | Done |

## Highlights & Mini Projects
- **Week 1:** Menu-driven CLI Calculator & reproducible Number-Guessing Game
- **Week 2:** In-Memory Chat History Manager & Pre-RAG Keyword Search Engine
- **Week 3:** Persistent Chat Logger (`JSON` + `JSONL`) & Document Ingestion Pipeline (`SHA-256` dedup)
- **Week 4:** Mini Async LLM Client Wrapper (`429` retries + semaphore) & Tool-Calling Agent Loop
- **Week 5:** In-Memory `MiniVectorStore` & Next-Token Sampling Simulator
- **Week 6:** Eval Dataset Builder, IQR Outlier Report & Stratified `train.jsonl` / `eval.jsonl` Split
- **Week 7:** Prompt A/B Eval Harness (`valid_json_rate`, `accuracy`, `tokens`, `cost`)

## Quick Start
1. Clone the repo:
   ```bash
   git clone https://github.com/omkar333333/genai-2027.git
   cd genai-2027
   ```
2. Open any notebook in VS Code or Jupyter (`Shift + Enter` to run). All Week 1–7 notebooks run with Python 3.11+ standard library only — no extra installs required!
