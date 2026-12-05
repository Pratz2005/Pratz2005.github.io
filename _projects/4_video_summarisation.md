---
layout: page
title: Multimodal video summarisation on a 24GB budget
description: Panasonic R&D Center Singapore. A VLM, face recognition, audio-to-text and multi-agent LLM pipeline fit within a client's GPU limit.
importance: 2
category: systems
---

**AI Research Intern, Panasonic R&D Center Singapore** (Jan 2026 to May 2026)

I built a movie-summarisation pipeline for a client that extracts the scenes relevant to a prompt, combining a **Video Language Model (VLM)**, face recognition, audio-to-text and a **multi-agent LLM** framework.

- **Choosing models.** Reading VLM architecture papers, I found many were built on the same underlying base models and differed mainly in training recipe or data, not architecture. So memory came down to the **language model's size and the number of visual tokens**, which guided which candidate models to test.
- **Fitting the client's hardware.** The client's GPU limit was **24GB of VRAM**. We tested on a **V100**, capping memory at 24GB to match. Flash attention is not supported on the V100, so I used **PyTorch's Scaled Dot Product Attention (SDPA)** instead, and used **vLLM** to experiment with different architectures.
- **Benchmarking.** Reproduced published VLM architectures and benchmarked vision models for open-vocabulary, open-world and few-shot detection under domain shift and zero-shot settings.
- Led research on multimodal data fusion and multi-agent LLM frameworks with PyTorch, Hugging Face and LangChain to guide the pipeline design.

The main lesson: model results on paper only matter when you can reproduce them on your own hardware. This project is what got me into inference engineering.
