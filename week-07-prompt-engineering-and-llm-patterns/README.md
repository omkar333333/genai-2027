# Week 7: Prompt Engineering, Structured Outputs & LLM Patterns

> Month 2, Week 7 — 2027 Generative AI Engineer Roadmap  
> Day-by-day notebooks: [`week-07-prompt-engineering-and-llm-patterns/`](.) (`day1` → `day7`)

## TL;DR

- Always **reserve output tokens** when budgeting your context window, and wrap untrusted docs/input in clear delimiters (`<context>...</context>`).
- Use **few-shot examples**, **Chain-of-Thought**, and **self-consistency majority voting** to improve reasoning accuracy.
- Extract JSON safely from ```` ```json ```` fences, **validate schemas strictly** (types, enums, ranges), and feed errors back in an **auto-repair retry loop**.
- Layer **guardrails** (length cap, PII/key redaction, injection checks, citation verification) on both inputs and outputs.
- Use **generators (`yield`)** for streaming, **SHA-256 prompt caching** for cost savings, and **A/B eval harnesses** to pick winning prompts objectively.

---

## Cheat Sheet

| Pattern | Core Idea | Metric / Safety |
| :--- | :--- | :--- |
| **Context budget** | `max_ctx - reserve_out` | Trim retrieved docs cleanly |
| **Few-shot** | Include 2–5 `<example>` pairs | Higher format reliability |
| **Self-consistency** | Sample `N` times → majority vote | Reduces random errors |
| **Structured output** | Extract JSON → validate schema → auto-repair | `valid_json_rate` |
| **Guardrails** | Redact PII/keys, check citations `[doc-N]` | `hallucinated_citations == 0` |
| **Streaming** | `yield token` generator | Lower perceived TTFT |
| **Caching** | `sha256(model \| temp \| prompt)` | `cache_hit_rate` |
| **A/B Eval** | Compare `v1` vs `v2` on golden JSONL | `accuracy`, `cost`, `tokens` |

---

## Common Pitfalls

- **Trusting raw LLM text as valid JSON** without fence stripping and schema validation.
- **Evaluating prompts by "vibes"** instead of a fixed golden test set.
- **Caching without `model` or `temperature` in the key** returns stale cross-model replies.
- **Relying solely on regex for prompt injection** — treat all retrieved/user text as untrusted data.

---

## 5 Interview Questions & Brief Answers

1. **Why use delimiters around user input/retrieved docs?** Clearly separates instructions from untrusted data, improving accuracy and reducing prompt injection risk.
2. **What is self-consistency prompting?** Sampling multiple reasoning paths and choosing the majority final answer to boost reliability.
3. **How do you handle invalid JSON from an LLM?** Strip markdown fences, parse with `try/except`, validate against a schema (e.g. Pydantic), and retry with the validation error message.
4. **What belongs in a prompt cache key?** Model name, temperature/sampling params, system prompt, and normalized user prompt.
5. **What is TTFT?** Time To First Token — how fast the user sees the start of a streamed answer.

---

## Official Documentation

- [Python `re` Regular Expressions](https://docs.python.org/3/library/re.html)
- [Python Generators (`yield`)](https://docs.python.org/3/howto/functional.html#generators)
- [Pydantic Documentation](https://docs.pydantic.dev/latest/)
