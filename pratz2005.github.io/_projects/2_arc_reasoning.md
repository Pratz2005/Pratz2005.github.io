---
layout: page
title: Probing LLM reasoning on ARC
description: Undergraduate research on whether LLMs infer rules or memorise demonstrations, using the Abstraction and Reasoning Challenge.
importance: 2
category: research
---

**Advisor:** [Prof. Arvind Easwaran](https://personal.ntu.edu.sg/arvinde/), NTU (Aug 2024 to Jun 2025)

The **Abstraction and Reasoning Challenge (ARC)** is a set of problems that are easy for humans but hard for LLMs, largely because LLMs lean on patterns from their training data instead of inferring the rule from the input.

- Designed a **Chain-of-Thought pipeline** that extracts interpretable action sequences on grid-based ARC tasks directly from the LLM, with no regex or post-processing.
- Evaluated **DeepSeek-7B** on few-shot generalisation. On a simple task (invert every bit in a bit matrix) the model succeeded. But when the prompt stayed the same and only the instruction changed to flipping just the 1s, the model kept applying the demonstrated rule.
- This points to **in-context memorisation**: the model pattern-matches the prompt's example rather than understanding it. Analysing these failure modes surfaced key gaps in abstraction and spatial reasoning.

This project showed me _what_ the model does, and motivated my Final Year Project on _when and why_ it fails in safety-critical planning.
