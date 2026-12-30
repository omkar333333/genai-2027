# Week 1: Python & Programming Fundamentals

> Month 1, Week 1 — 2027 Generative AI Engineer Roadmap  
> Companion notebook: [`week1_all_in_one_revision.ipynb`](./week1_all_in_one_revision.ipynb)

## TL;DR

- Python uses **dynamic typing**: variables point to values, and values carry the type (`int`, `float`, `str`, `bool`, `None`).
- **f-strings** (`f"Hello {name}"`) are the cleanest way to build AI prompts and format outputs.
- **Operators** handle token math (`/`, `//`, `%`), running totals (`+=`), safety checks (`and`/`or`/`not`), and keyword checks (`in`).
- **Conditionals & truthy/falsy values** route requests, validate API responses, and catch edge cases like `None` or division by zero.
- **Loops** (`for`, `while`, `range()`, `break`, `continue`, `else`) power batch jobs, data cleaning, and API retry logic.

---

## Mental Model: Labeled Sticky Notes

Think of a Python variable not as a fixed box carved for one shape, but as a **sticky note** placed on a value object in memory.

- Writing `max_tokens = 512` sticks the label `max_tokens` onto the integer `512`.
- Reassigning `max_tokens = "512"` simply peels the sticky note off `512` and sticks it onto the string `"512"`.
- `type(max_tokens)` checks the object the sticky note is currently stuck on.

This explains dynamic typing instantly: **names don't have fixed types; objects do.**

---

## Core Concepts

### 1. Variables & Dynamic Typing
- **Naming rules:** Use `snake_case`, start with a letter or `_`, avoid spaces/hyphens, and don't overwrite keywords (`if`, `for`, `None`, `True`).
- **GenAI tie-in:** Clean names (`system_prompt`, `retry_count`, `api_response`) make prompt pipelines easy to read and debug.

```python
model = "gpt-4o-mini"
max_tokens = 256
print(f"{model}: {type(model).__name__}, {max_tokens}: {type(max_tokens).__name__}")

max_tokens = str(max_tokens)  # reassigned to a str
print(f"After str(): {max_tokens!r} ({type(max_tokens).__name__})")
```

### 2. Core Data Types & Type Conversion
- `int`: whole numbers (counts, token limits, retry attempts)
- `float`: decimals (temperature, similarity scores, costs)
- `str`: text (prompts, JSON strings, model replies)
- `bool`: `True` or `False` (flags like `stream=True`)
- `None`: intentional absence of a value (optional parameters, missing output)
- **GenAI tie-in:** Configs loaded from `.env` or `input()` arrive as `str`, so converting with `int()`, `float()`, `str()`, or `bool()` keeps API calls from crashing.

```python
raw_temp = "0.7"
temp = float(raw_temp)          # "0.7" -> 0.7
truncated = int(0.9)            # 0 (truncates, does NOT round)
stop_seq = None
print(f"temp={temp}, truncated={truncated}, has_stop={stop_seq is not None}")
```

### 3. Operators
- **Arithmetic:** `+`, `-`, `*`, `/` (always returns `float`), `//` (floor divide), `%` (remainder), `**` (power)
- **Comparison:** `==`, `!=`, `<`, `<=`, `>`, `>=`
- **Logical:** `and`, `or`, `not` (short-circuit evaluation)
- **Assignment:** `=`, `+=`, `-=`, `*=`, `/=`
- **Membership:** `in`, `not in`
- **GenAI tie-in:** Compute batch counts (`//`, `%`), track token usage (`+=`), gate unsafe requests (`and`/`or`), and filter prompt keywords (`in`).

```python
tokens = 1250
total_tokens = 0
total_tokens += tokens
has_keyword = "summarize" in "Please summarize this doc.".lower()
allowed = (total_tokens <= 2000) and has_keyword
print(f"chunks={tokens // 500}, rem={tokens % 500}, allowed={allowed}")
```

### 4. Basic Input & Output (`print()`, `input()`, f-strings)
- `input()` always returns a `str` — wrap with `int()` or `float()` when expecting numbers.
- f-strings let you embed variables, expressions, and format specifiers like `:.2f` or `:.1%`.
- **GenAI tie-in:** f-strings are how you inject user questions and context into prompt templates.

```python
topic = "transformers"
max_words = int("40")  # simulating int(input("Max words: "))
cost = 0.01234
print(f"Explain {topic} in {max_words} words. Est. cost: ${cost:.4f}")
```

### 5. Conditionals (`if` / `elif` / `else`, Truthy/Falsy, Nesting)
- Python executes the **first** matching branch top-to-bottom.
- **Falsy values:** `False`, `None`, `0`, `0.0`, `""`, `[]`, `{}`, `set()`. Almost everything else is **truthy**.
- **Nested conditionals:** Useful for follow-up checks, though shallow nesting stays clearer.
- **GenAI tie-in:** Route queries to different models, check `if response:` before parsing, and guard against `None` keys.

```python
score = 92
if score >= 90:
    grade = "A"
    if score >= 95:
        grade = "A+"
elif score >= 80:
    grade = "B"
else:
    grade = "C"

reply = ""
status = f"ok: {reply}" if reply else "empty reply (falsy)"
print(f"grade={grade}, status={status}")
```

### 6. Loops (`for`, `while`, `range()`, `break`, `continue`, `else`)
- `for` + `range(start, stop, step)`: `stop` is **exclusive**.
- `while`: runs until condition turns `False` (always update the counter!).
- `break`: stops the loop immediately.
- `continue`: skips to the next iteration.
- `else` on a loop: runs **only if the loop finished without `break`**.
- **GenAI tie-in:** Clean blank lines (`continue`), retry flaky APIs (`for` + `break` + `else`), and stream chunks until done (`while`).

```python
for attempt, code in enumerate([503, 500, 200], start=1):
    if code == 200:
        print(f"Succeeded on attempt {attempt}")
        break
else:
    print("All retries failed")
```

### 7. Mini Projects Built This Week
- **CLI Calculator (menu-driven):** Combines a loop, `if`/`elif`/`else`, functions, type conversion, and a zero-division guard — just like an AI tool-calling dispatcher.
- **Number-Guessing Game:** Uses `random.randint()`, `random.seed()`, a `while` loop, attempt counter, and `break`/`else` — practicing reproducible testing.

---

## Cheat Sheet

| Category | Syntax / Symbol | Meaning / Example |
| :--- | :--- | :--- |
| **Data Types** | `int` / `float` | `512`, `0.7` (whole / decimal numbers) |
| | `str` | `"hello"` (text; immutable sequence) |
| | `bool` | `True`, `False` |
| | `None` | `None` (`NoneType` — no value) |
| **Conversions** | `int(x)`, `float(x)`, `str(x)`, `bool(x)` | Convert between types; `int(0.9)` → `0` |
| **Arithmetic** | `+`, `-`, `*`, `/` | Add, sub, mul, float divide (`4 / 2` → `2.0`) |
| | `//`, `%`, `**` | Floor div (`7 // 2` → `3`), modulo (`7 % 2` → `1`), power |
| **Comparison** | `==`, `!=`, `<`, `<=`, `>`, `>=` | Returns `bool`; use `is None` for `None` |
| **Logical** | `and`, `or`, `not` | Combine or invert boolean expressions |
| **Assignment** | `=`, `+=`, `-=`, `*=`, `/=` | Assign or update in place |
| **Membership** | `in`, `not in` | `"a" in "cat"` → `True` (case-sensitive) |
| **I/O** | `print(f"{x:.2f}")`, `input("...")` | Formatted output; input always returns `str` |
| **Conditionals** | `if cond: ... elif cond: ... else:` | Run first truthy branch |
| **Loops** | `for i in range(start, stop, step):` | Definite loop (`stop` excluded) |
| | `while cond:` | Repeat while `cond` is truthy |
| | `break` / `continue` / loop `else:` | Exit / skip turn / run if no `break` |

---

## Common Pitfalls

- **Treating `input()` as a number:** `input()` always returns `str`. Without `int()`/`float()`, `"5" + "3"` becomes `"53"`.
- **Using `=` instead of `==` (or `== None` instead of `is None`):** `=` assigns; `==` compares values; `is None` checks identity.
- **Off-by-one `range()` bounds:** `range(1, 10)` ends at `9`. Always add `+ 1` to include the upper bound.
- **Wrong `if`/`elif` order:** Put narrow/specific checks first (e.g., check `% 15 == 0` before `% 3 == 0` in FizzBuzz).
- **Infinite `while` loops:** Forgetting to update the loop condition/counter hangs your script.

---

## 5 Interview Questions & Brief Answers

1. **What does "Python is dynamically typed" mean?**  
   Types belong to values/objects at runtime, not to variable names. You can reassign the same variable name to a different type (`x = 5`, then `x = "five"`), and check the current type with `type(x)`.

2. **What is the difference between `/` and `//` in Python 3?**  
   `/` is true division and always returns a `float` (`6 / 3` → `2.0`). `//` is floor division, rounding down to the nearest whole number (`7 // 2` → `3`, `-7 // 2` → `-4`).

3. **Why should you check `x is None` instead of `x == None`?**  
   `None` is a singleton object in Python. `is None` checks object identity directly (faster, PEP 8 standard) and cannot be fooled by a custom class overriding `__eq__`.

4. **Which values are falsy in Python, and why do they matter?**  
   `False`, `None`, `0`, `0.0`, `""`, and empty containers (`[]`, `{}`, `()`, `set()`). They let you write clean checks like `if not api_reply:` to catch missing or empty outputs.

5. **When does the `else` block on a `for` or `while` loop execute?**  
   It runs **only** if the loop finishes normally without hitting a `break` statement. It is handy for search and retry loops ("if we never broke out with a success, handle failure").

---

## Official Documentation

- [The Python Tutorial — An Informal Introduction to Python](https://docs.python.org/3/tutorial/introduction.html)
- [The Python Tutorial — More Control Flow Tools](https://docs.python.org/3/tutorial/controlflow.html)
- [Python Built-in Types & Truth Value Testing](https://docs.python.org/3/library/stdtypes.html)
