---
layout: page
title: Continuous batching LLM serving engine
description: A from-scratch LLM serving engine modelled on vLLM and SGLang, with a paged KV cache and chunked prefill.
importance: 1
category: systems
# github: https://github.com/Pratz2005/REPO-NAME   # PLACEHOLDER: uncomment and add the repo link
---

A from-scratch LLM serving engine, written in Python and modelled on **vLLM** and **SGLang**.

- **Paged KV cache.** A block allocator with per-request block tables, so the engine does not need to reserve maximum-length memory for every request up front.
- **Continuous batching scheduler** with **chunked prefill** under a shared token budget, so long prompts do not stall decoding for other requests.
- **Recompute preemption** when the cache fills up.
- Validated with 12 unit tests.
