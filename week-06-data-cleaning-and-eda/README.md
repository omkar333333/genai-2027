# Week 6: Data Handling, Cleaning, EDA & Dataset Prep

> Month 2, Week 6 — 2027 Generative AI Engineer Roadmap  
> Day-by-day notebooks: [`week-06-data-cleaning-and-eda/`](.) (`day1` → `day7`)

## TL;DR

- Inspect every dataset's **shape, missing values, types, and class balance** before training or evaluating.
- Clean text, deduplicate, **drop** missing core fields, and **impute** missing numerics with the **median**.
- Use the **IQR rule** (`Q3 + 1.5 * IQR`) to catch latency/cost spikes.
- Combine tables with **inner/left joins** and summarize by group (`groupby`).
- Always make **stratified, leak-free train/val/test splits** and save them as `.jsonl`.

---

## Cheat Sheet (Pure Python ↔ Pandas)

| Task | Pure Python | Pandas Equivalent |
| :--- | :--- | :--- |
| Shape | `(len(rows), len(rows[0]))` | `df.shape` |
| Value counts | `Counter(r[c] for r in rows)` | `df[c].value_counts()` |
| Drop missing | `[r for r in rows if r[c]]` | `df.dropna(subset=[c])` |
| Impute median | `median(vals)` | `df[c].fillna(df[c].median())` |
| Left join | dict lookup by key | `pd.merge(a, b, on="id", how="left")` |
| Group by | `defaultdict(list)` | `df.groupby("model").mean()` |

---

## Common Pitfalls

- **Data leakage:** duplicates or overlapping prompts appearing in both train and test inflate eval scores falsely.
- **Unstratified splits** on imbalanced datasets can leave zero rare cases in `test`.
- **Mean imputation with huge outliers** distorts typical values — prefer **median**.
- **Forgetting Unicode normalization (`NFKC`)** leaves invisible junk characters in scraped text.

---

## 5 Interview Questions & Brief Answers

1. **Why is median safer than mean for imputing latency?** Median ignores extreme tail spikes (e.g., one 10-second timeout).
2. **What is data leakage?** Information from the test/eval set (or future) leaking into training/tuning, producing unrealistically high metrics.
3. **Inner join vs left join?** Inner keeps only matching keys; left keeps all rows from the left table and fills missing matches with `None`/`NaN`.
4. **Why stratify splits?** Preserves label proportions across train/val/test, especially for rare classes.
5. **What is BPE tokenization intuition?** Starts from characters and iteratively merges the most frequent adjacent pairs so common words become 1 token while rare words split cleanly.

---

## Official Documentation

- [Python `statistics` Module](https://docs.python.org/3/library/statistics.html)
- [Python `csv` Module](https://docs.python.org/3/library/csv.html)
- [Pandas User Guide (10 Minutes)](https://pandas.pydata.org/docs/user_guide/10min.html)
