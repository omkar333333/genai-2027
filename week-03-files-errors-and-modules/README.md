# Week 3: Files, JSON/CSV, Exceptions, Modules & Setup

> Month 1, Week 3 — 2027 Generative AI Engineer Roadmap  
> Day-by-day notebooks: [`week-03-files-errors-and-modules/`](.) (`day1` → `day7`)

## TL;DR

- Always read/write files inside **`with open(path, mode, encoding="utf-8")`** and build cross-platform paths with **`pathlib.Path`**.
- Use **JSON** for APIs/configs, **JSONL** (one JSON object per line) for streaming LLM fine-tuning/eval datasets, and **CSV `DictReader`/`DictWriter`** (`newline=""`) for tables.
- Handle flaky APIs and bad JSON with specific **`try`/`except`/`else`/`finally`** blocks, `raise`, custom exceptions, and **exponential backoff retries**.
- Lean on Python's **standard library** (`re`, `hashlib`, `Counter`, `@dataclass`, `@lru_cache`, `datetime`) before adding extra packages.
- Isolate every project with **`.venv`**, pin deps in `requirements.txt`, and keep **`.env` + `.venv/` in `.gitignore`**.

---

## Mental Model: The Reliable Data Pipeline

Think of Week 3 as the **plumbing around your AI model**:
- **`pathlib` + `with open`** = clean **pipes** bringing docs in and logs out safely.
- **JSON / JSONL / CSV** = standardized **shipping crates** every AI tool understands.
- **`try`/`except` + backoff** = **pressure valves** so one bad record or HTTP `429` doesn't burst the app.
- **`venv` + `.env` + `.gitignore`** = **separate locked rooms** so projects don't clash and API keys stay private.

---

## Core Concepts

### 1. Files & `pathlib.Path`
```python
from pathlib import Path

for path in sorted(Path("docs").rglob("*.md")):
    text = path.read_text(encoding="utf-8")
```

### 2. JSON, JSONL & CSV
```python
import json, csv

data = json.loads('{"ok": true}')         # 's' = string
text = json.dumps(data, indent=2)
with open("train.jsonl", "a", encoding="utf-8") as f:
    f.write(json.dumps({"prompt": "hi"}) + "\n")
with open("evals.csv", "r", encoding="utf-8", newline="") as f:
    rows = list(csv.DictReader(f))
```

### 3. Exceptions & Exponential Backoff
```python
try:
    payload = json.loads(raw)
except json.JSONDecodeError as err:
    payload = {}
# Backoff delays: [min(cap, base * 2**i) for i in range(retries)]
```

### 4. Stdlib Power Tools
```python
import hashlib, re
from dataclasses import dataclass

digest = hashlib.sha256(text.encode("utf-8")).hexdigest()[:12]
safe = re.sub(r"sk-[A-Za-z0-9_-]+", "[API_KEY]", text)
```

### 5. Virtual Environments & Secrets (PowerShell)
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

---

## Cheat Sheet

| Topic | Key Syntax / Command | Remember |
| :--- | :--- | :--- |
| **File modes** | `"r"`, `"w"`, `"a"`, `"x"` | `"w"` overwrites; `"a"` appends; pass `encoding="utf-8"` |
| **`pathlib`** | `p = dir / "a.md"`, `p.rglob("*.md")` | `.name`, `.stem`, `.suffix`, `.mkdir(parents=True, exist_ok=True)` |
| **JSON** | `load`/`dump` (file) · `loads`/`dumps` (str) | No trailing commas; double quotes only |
| **JSONL** | One JSON object per line | Stream line-by-line; safe to append |
| **CSV** | `csv.DictReader` / `DictWriter` | Pass `newline=""` to `open()`; cast numeric strings |
| **Exceptions** | `try` / `except Err:` / `else:` / `finally:` | Never use bare `except:` |
| **Stdlib** | `Counter`, `re.sub`, `hashlib`, `@dataclass`, `@lru_cache` | Use raw strings `r"..."` for regex |
| **Setup** | `python -m venv .venv`, `pip freeze > requirements.txt` | Put `.env` and `.venv/` in `.gitignore` |

---

## Common Pitfalls

- **Forgetting `encoding="utf-8"`** causes Windows `cp1252` crashes on emojis and smart quotes.
- **Calling `json.load(str)`** fails — use `json.loads()` for strings and `json.load()` for files.
- **Forgetting `newline=""`** with `csv.writer` creates blank extra lines on Windows.
- **Bare `except:`** hides real bugs and swallows `KeyboardInterrupt`.
- **Naming a file `json.py` or `random.py`** shadows Python's standard library modules.

---

## 5 Interview Questions & Brief Answers

1. **Why is `with open(...)` better than manually calling `open()` and `close()`?**  
   `with` uses a context manager that guarantees the file is closed and flushed even if an exception occurs inside the block, preventing resource leaks.

2. **What is the difference between JSON and JSONL, and when is JSONL better?**  
   JSON stores one root object/array that must be parsed all at once. JSONL stores one independent JSON object per line, so you can stream huge datasets line-by-line and append new records without rewriting the file.

3. **Why should you catch specific exceptions instead of bare `except:`?**  
   Specific `except` clauses handle only the errors you actually expect (like `json.JSONDecodeError` or `FileNotFoundError`), so unexpected bugs, typos, and `KeyboardInterrupt` aren't silently swallowed.

4. **What does `if __name__ == "__main__":` do?**  
   It ensures a script's entrypoint/demo code runs only when the file is executed directly (`python app.py`), not when another module imports functions from it.

5. **Why use virtual environments (`.venv`) and `.env` files?**  
   `.venv` isolates dependencies per project to avoid version conflicts; `.env` (listed in `.gitignore`) keeps secret API keys out of source control.

---

## Official Documentation

- [Python Tutorial — Input and Output (Files & JSON)](https://docs.python.org/3/tutorial/inputoutput.html)
- [Python Docs — `pathlib` Object-oriented filesystem paths](https://docs.python.org/3/library/pathlib.html)
- [Python Tutorial — Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)
