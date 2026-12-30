# Week 4: OOP, Logging, Unit Testing, HTTP/APIs & Async Basics

> Month 1, Week 4 — 2027 Generative AI Engineer Roadmap  
> Day-by-day notebooks: [`week-04-oop-testing-apis-and-async/`](.) (`day1` → `day7`)

## TL;DR

- **OOP & `@dataclass`** structure AI clients, messages, configs (`__post_init__` validation), and swappable tool/retriever plugins (prefer **composition** over deep inheritance).
- **`logging`** beats `print()` with severity levels (`DEBUG` → `CRITICAL`), timestamps, and searchable **JSON logs** (always mask secrets).
- **Unit testing (`unittest` / `pytest`)** mocks LLM calls so tests run in milliseconds for \$0 and stay deterministic.
- **HTTP/REST APIs** use Method + URL + Headers (`Authorization: Bearer`) + JSON Body — retry **`429`/`5xx`** with backoff, fix **`400`/`401`/`404`**, and always set a **`timeout`**.
- **`asyncio.gather()`** runs I/O-bound LLM calls concurrently for huge speedups — cap load with **`asyncio.Semaphore`** and guard hangs with **`asyncio.wait_for`**.

---

## Mental Model: The AI Service Crew

Think of Week 4 as turning a solo Python script into a **small, reliable service crew**:
- **Classes / `@dataclass`** = clear **job roles & checklists** for each component (`Client`, `Config`, `Tool`).
- **`logging`** = the **flight recorder** logging every token, retry, and failure.
- **`unittest` + `Mock`** = **crash-test dummies** verifying logic without spending real API money.
- **REST + `asyncio`** = **parallel couriers** sending HTTP JSON requests simultaneously without blocking.

---

## Core Concepts

### 1. Classes, `@dataclass` & `@property`
```python
from dataclasses import dataclass

@dataclass
class LLMConfig:
    model: str = "gpt-4o-mini"
    temperature: float = 0.3

    def __post_init__(self) -> None:
        if not (0.0 <= self.temperature <= 2.0):
            raise ValueError("temperature out of range")
```

### 2. Logging (Structured JSON)
```python
import json, logging
logger = logging.getLogger("app")
logger.setLevel(logging.INFO)
print(json.dumps({"level": "INFO", "event": "llm_ok", "tokens": 120}))
```

### 3. Unit Testing & Mocking
```python
from unittest.mock import Mock
fake_api = Mock(return_value={"text": "mocked reply"})
assert fake_api("hi")["text"] == "mocked reply"
fake_api.assert_called_once_with("hi")
```

### 4. HTTP Status Handling
```python
# 2xx -> parse JSON | 429 & 5xx -> retry with backoff | other 4xx -> fix request
retryable = status == 429 or 500 <= status < 600
```

### 5. Concurrent Async Calls
```python
import asyncio

async def run_all(prompts):
    sem = asyncio.Semaphore(5)
    async def one(p):
        async with sem:
            return await fake_call(p)
    return await asyncio.gather(*(one(p) for p in prompts), return_exceptions=True)
```

---

## Cheat Sheet

| Topic | Key Syntax | Remember |
| :--- | :--- | :--- |
| **OOP** | `class X:`, `def __init__(self):`, `super().__init__()` | Put mutable fields in `__init__`, not on the class |
| **`@dataclass`** | `@dataclass` + `__post_init__` | Auto `__init__`, `__repr__`, `__eq__` |
| **`@property`** | `@property def remaining(self):` | Access as `obj.remaining` (no `()`) |
| **Logging** | `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` | Never log API keys or raw PII |
| **Testing** | `unittest.TestCase`, `assertRaises`, `Mock` | Mock external APIs; test edge cases |
| **HTTP** | `POST`, `Authorization: Bearer`, `timeout=30` | Retry `429`/`5xx`, not `401`/`404` |
| **Async** | `async def`, `await`, `asyncio.run`, `gather` | Use `await asyncio.sleep()`, never `time.sleep()` |
| **Safety** | `Semaphore(n)`, `wait_for(..., timeout=t)` | Prevent rate limits and hung calls |

---

## Common Pitfalls

- **Mutable class attributes (`messages = []` on the class)** get shared across every object instance.
- **Forgetting `await`** returns a coroutine object instead of running the call.
- **Calling `time.sleep()` inside `async def`** blocks the entire event loop.
- **Running `for p in ps: await call(p)`** stays sequential — use `asyncio.gather()` for concurrency.
- **Retrying `401` / `400` / `404`** wastes time; fix the key, payload, or URL instead.

---

## 5 Interview Questions & Brief Answers

1. **Why prefer composition over deep inheritance?**  
   Composition ("has-a") lets you swap parts like retrievers or clients easily and test them in isolation without rigid parent-child coupling.

2. **Why is `logging` better than `print()` in production?**  
   `logging` adds severity levels, timestamps, handlers, and structured JSON output that can be filtered, routed, and searched without modifying application code.

3. **How do you unit test code that calls an LLM API?**  
   Use dependency injection or `unittest.mock.Mock` to replace the API call with a fake response, testing parsing, validation, retries, and error handling deterministically for free.

4. **Which HTTP status codes should trigger retries?**  
   Transient failures like `429` (rate limit) and `5xx` (`500`, `502`, `503`, `504`) with capped exponential backoff. Client bugs (`400`, `401`, `404`) should fail fast.

5. **When does `asyncio` actually speed up a Python program?**  
   For **I/O-bound** work (network/API calls, database queries) where tasks spend most of their time waiting. It does not speed up heavy CPU-bound math on one thread.

---

## Official Documentation

- [Python Tutorial — Classes](https://docs.python.org/3/tutorial/classes.html)
- [Python Docs — `unittest` Unit testing framework](https://docs.python.org/3/library/unittest.html)
- [Python Docs — `asyncio` Asynchronous I/O](https://docs.python.org/3/library/asyncio.html)
