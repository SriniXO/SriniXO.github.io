---
title: Parallel ensemble inference
order: 3
summary: BERT, RoBERTa and ELECTRA vote together on news articles. Running them in parallel on one laptop GPU cut a job of over six hours to under fifteen minutes.
tools: PyTorch, CUDA streams, Hugging Face Transformers
repo: https://github.com/SriniXO/Parallel-Ensemble-GPU
figure: ensemble.svg
alt: Bar chart of speed-up over the CPU ensemble. Single BERT on CPU 2.8 times, GPU sequential 24.7 times, GPU parallel 26.4 times.
result: 26.4× faster than the CPU ensemble, at the same 93.6% accuracy.
byline: High-performance computing project, on an RTX 3050 laptop GPU
caption: Speed-up over running the same three-model ensemble on the CPU.
tag: systems
---
## The question

An ensemble is usually more accurate than one model, but it costs three times the compute. How much of that cost can a single consumer GPU win back?

## Method

I fine-tuned all three models on AG News, then timed four ways of running 100,000 articles on an RTX 3050 laptop GPU with 6 GB of memory. The parallel version runs each model in its own CUDA stream.

## Results

| Mode | Accuracy | Wall time | Speed-up |
|---|---|---|---|
| BERT alone, CPU | 92.9% | 8,151 s | 2.8× |
| Ensemble, CPU | 93.6% | 23,020 s | 1× |
| Ensemble, GPU, one after another | 93.6% | 932 s | 24.7× |
| Ensemble, GPU, in parallel | 93.6% | 871 s | 26.4× |

Most of the gain comes from moving to the GPU. CUDA streams add about 7% on top, and use 2.4 GB of GPU memory instead of 0.9 GB.

## Limits

The 100,000 articles are the 7,600-article test set repeated, so accuracy is measured on the original 7,600.
