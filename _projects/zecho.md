---
title: Zecho
order: 4
summary: Answers questions about SEC filings, cites the exact page for each claim, and says so when the evidence is missing.
tools: LangGraph, Qdrant, bge-m3, FastAPI
repo: https://github.com/SriniXO/Zecho
figure: zecho.svg
alt: Diagram. A question goes through hybrid search, reranking and a numeric check to an answer with the page cited.
result: The best setup finds 49% of the evidence in its top five passages, up from 38%.
byline: Retrieval project, measured on FinanceBench
caption: A question's path to an answer with the page cited.
tag: language
---
## How it works

1. A router reads the company and fiscal period from the question, so filings from different years are not mixed up.
2. Dense and keyword search run together, and a reranker keeps the best five passages.
3. The language model answers from those passages only, with page citations. Growth rates and ratios are calculated in Python.
4. A check confirms that every number in the answer appears in the evidence. If one does not, the system rewrites the query and tries once more, then declines to answer.

## Results so far

Retrieval is measured on 50 questions from the public FinanceBench benchmark. Recall@5 is how much of the evidence appears in the top five passages.

| Setup | Recall@5 |
|---|---|
| Dense search | 0.38 |
| Dense and keyword search | 0.32 |
| With reranker | 0.42 |
| With company and period filters | 0.43 |
| With section-aware chunks | 0.41 |
| With context added to each chunk | 0.49 |

## Limits

Retrieval still misses about half of the evidence, so that is what I am working on. Answer accuracy has not been reported yet.
