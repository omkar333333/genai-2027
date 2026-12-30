# Week 2: Data Structures & Functions

> Month 1, Week 2 — 2027 Generative AI Engineer Roadmap  
> Day-by-day notebooks: [`week-02-data-structures-and-functions/`](.) (`day1` → `day7`)

## TL;DR

- **`list`** (`[]`) holds ordered, changeable sequences like chat messages, chunks, and embeddings — slice with `[-N:]` for sliding memory windows.
- **`tuple`** (`()`) holds ordered, **immutable** records (like `(model, temp)`), supports unpacking, and works as a dict key for caching.
- **`set`** (`set()`) holds unique items with instant membership lookup and Venn math (`|`, `&`, `-`, `^`) — perfect for deduplicating docs and checking blocklists.
- **`dict`** (`{}`) models key-value JSON API payloads — always use `.get(key, default)` for optional fields and `.items()` to loop.
- **Comprehensions & functions** (`def`, type hints, docstrings, `return`, `None` defaults, `lambda`) turn messy scripts into clean, reusable AI tools.

---

## Mental Model: The Organized Toolbox

Think of Python's 4 core containers like compartments in a workshop toolbox:
- **`list`** = a numbered **conveyor belt** (order matters; items come and go).
- **`tuple`** = a **sealed shipping label** (order matters; never edit after printing).
- **`set`** = a **guest checklist** (no duplicates allowed; instant *"is X inside?"*).
- **`dict`** = a **labeled filing cabinet** (grab any folder instantly by its label/key).

And **functions** are the **reusable power tools** you hand to your app — or to an AI agent via tool calling.

---

## Core Concepts

### 1. Lists & Slicing
```python
chunks = ["intro", "setup", "rag", "evals", "deploy"]
recent = chunks[-2:]                  # ['evals', 'deploy']
top = sorted([0.6, 0.9, 0.8], reverse=True)
safe_copy = chunks.copy()             # avoid aliasing (b = a)
```

### 2. Tuples & Sets
```python
model, temp = ("gpt-4o-mini", 0.7)    # unpacking
single = ("only",)                    # trailing comma required!
overlap = {"rag", "llm"} & {"llm", "eval"}  # {'llm'}
```

### 3. Dictionaries (JSON-Like LLM Payloads)
```python
resp = {"choices": [{"message": {"content": "Hi!"}}], "usage": {"total_tokens": 9}}
reply = resp["choices"][0]["message"]["content"]
tokens = resp.get("usage", {}).get("total_tokens", 0)
```

### 4. Comprehensions & String Cleaning
```python
raw = ["  Hello  ", "", "RAG!"]
clean = [x.strip().lower() for x in raw if x.strip()]
lengths = {w: len(w) for w in clean}
```

### 5. Functions, Scope & `lambda`
```python
def add_msg(role: str, content: str, history: list | None = None) -> list:
    if history is None:
        history = []
    history.append({"role": role, "content": content})
    return history

ranked = sorted([{"s": 0.4}, {"s": 0.9}], key=lambda d: d["s"], reverse=True)
```

---

## Cheat Sheet

| Structure / Topic | Syntax | Key Operations / Gotchas |
| :--- | :--- | :--- |
| **`list`** | `[1, 2, 3]` | `append`, `extend`, `pop`, `remove`, `sorted(x)`, `x.copy()` |
| **Slicing** | `x[start:stop:step]` | `x[-3:]` last 3, `x[::-1]` reverse (`stop` excluded) |
| **`tuple`** | `(a, b)` / `(a,)` | Immutable, unpackable, hashable (usable as dict key) |
| **`set`** | `{1, 2}` / `set()` | Unique, unordered; `add`, `discard`, `|`, `&`, `-`, `^` |
| **`dict`** | `{"k": "v"}` | `.get(k, d)`, `.items()`, `setdefault()`, `d1 \| d2` |
| **Comprehensions** | `[e for x in it if c]` | Also `{k: v for ...}`, `{e for ...}`, `(e for ...)` |
| **Strings** | `"a b".split()` | Immutable; `.strip()`, `.join()`, `.replace()`, `.endswith()` |
| **Functions** | `def f(x: int = 0) -> int:` | `return`, `*args`, `**kwargs`, docstrings, LEGB scope |
| **Lambda** | `lambda x: x["score"]` | Short inline callback for `sorted`/`min`/`max` |

---

## Common Pitfalls

- **`x = my_list.sort()`** sets `x` to `None` — `.sort()` mutates in place; use `sorted(my_list)`.
- **`b = a` on lists/dicts** creates an alias, not a copy — use `.copy()`.
- **`s = {}` creates an empty dict**, not a set — always write `set()`.
- **`("hi")` is a `str`**, not a tuple — write `("hi",)` with a trailing comma.
- **Mutable default argument `def f(items=[]):`** shares the same list across every call — use `items=None`.

---

## 5 Interview Questions & Brief Answers

1. **What is the difference between a `list` and a `tuple`?**  
   Lists are mutable (can change size/items) and use `[]`; tuples are immutable and use `()`. Because tuples cannot change, they are safe for fixed records and hashable as dictionary keys (if their items are hashable).

2. **Why is `x in my_set` faster than `x in my_list`?**  
   A list scans elements one by one (`O(n)`), while a set uses a hash table for average constant-time lookup (`O(1)`), which makes a huge difference on large blocklists or deduplication tasks.

3. **What is the difference between `append()` and `extend()`?**  
   `append(x)` adds `x` as a single element (so `append([3, 4])` nests the list), while `extend(iterable)` adds each item individually to the end of the list.

4. **Why should you avoid mutable default arguments like `def fn(a=[]):`?**  
   Python evaluates default arguments once at function definition time, not on each call. Every call that omits `a` shares and mutates the exact same list. Fix by defaulting to `None` and creating `[]` inside the function.

5. **What does the LEGB rule stand for?**  
   It is the order Python searches for variable names: **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in.

---

## Official Documentation

- [Python Tutorial — Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python Tutorial — More on Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#more-on-defining-functions)
- [Python Built-in Types (Sequences, Sets, Mappings)](https://docs.python.org/3/library/stdtypes.html)
