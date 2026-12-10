---
title: "CUDAMender: Automated Agentic Performance-Aware CUDA Program Repair"
collection: publications
category: conferences
permalink: /publication/2026-12-09-cudamender
excerpt: "Accepted to ICSE 2027. CUDAMender is a multi-agent CUDA program repair system with a five-agent locate-before-fix workflow, performance-aware repair and validation, and sparse-attention-inspired context compaction, reaching 79.3% performance-gated repair success on CUDABeaver with GPT-5.4."
date: 2026-12-09
venue: "The 49th IEEE/ACM International Conference on Software Engineering (ICSE 2027)"
paperurl: "https://caiwending.github.io/assets/pdf/CUDAMender.pdf"
codeurl: "https://github.com/UMN-APEX-Lab/CUDAMender"
citation: '<b>S. Li</b>, J. Gao, M. Sun, M. Fazzini, C. Ding. &quot;CUDAMender: Automated Agentic Performance-Aware CUDA Program Repair.&quot; <i>The 49th IEEE/ACM International Conference on Software Engineering (ICSE)</i>, 2027.'
header:
  teaser: "publications/CUDAMender.png"
---

## Abstract

**Accepted to ICSE 2027.**

Large language models are increasingly used to generate CUDA kernels, yet many generated kernels still require debugging before they are correct, performant, and usable. We analyze three challenges that make CUDA debugging and CUDA program repair difficult for agents: failures often require input-dependent parallel reasoning, some functionally correct patches can ruin GPU performance, and long repair histories can overwhelm the model with stale evidence. We present **CUDAMender**, a multi-agent CUDA program repair system built around a five-agent locate-before-fix workflow, performance-aware repair prompting and validation, and a novel context compaction algorithm inspired by sparse attention. On CUDABeaver, an agentic CUDA program repair benchmark, CUDAMender achieves 79.3% performance-gated repair success with GPT-5.4. This improves over the current state-of-the-art agentic CUDA coding method by 11.8 percentage points and over pass@5 by 39.7 percentage points. The same system also improves aggregate repair success for smaller open-source models, showing that CUDAMender significantly enhances agents' CUDA program repair capability.

## Key Contributions

- A locate-before-fix workflow coordinating five agents (Analyzer, Executor, Verifier, Coder, Router) that gather static and dynamic evidence and produce a line-level diagnosis before patching
- Performance-aware repair prompting and a harness that validates functionally correct candidates against a performance gate
- A sparse-attention-inspired context compaction algorithm for long-horizon CUDA repair
- 79.3% performance-gated repair success on CUDABeaver with GPT-5.4, +11.8 points over the state-of-the-art agentic CUDA coding workflow and +39.7 points over pass@5

## Authors

**Shiyang Li**, Jingheng Gao, Muyun Sun, Mattia Fazzini, Caiwen Ding

*The 49th IEEE/ACM International Conference on Software Engineering (ICSE 2027).*

![CUDAMender System Overview](/images/publications/CUDAMender.png){: .align-center style="max-width: 100%;"}
