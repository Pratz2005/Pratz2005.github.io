---
layout: about
title: about
permalink: /
subtitle: Computer Science @ <a href='https://www.ntu.edu.sg/computing'>Nanyang Technological University</a>, Singapore. LLM safety, representation steering and inference systems.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>College of Computing and Data Science</p>
    <p>Nanyang Technological University</p>
    <p>Singapore</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

I'm a final-year Computer Science undergraduate at **Nanyang Technological University (NTU)**, Singapore, with a minor in Business (CGPA 4.71/5.00). I want to build LLMs that are **safe enough to trust in safety-critical settings** like robotics, and **efficient enough to serve at scale**.

My interest started in 2024 with a simple experiment: I asked an LLM to do a bit-flip task that a first-year CS student could solve, and it failed. Since then I have been working with [Prof. Arvind Easwaran](https://personal.ntu.edu.sg/arvinde/) on understanding when and why LLMs fail at reasoning and planning.

- **LLM reasoning.** On ARC-style tasks, I found that DeepSeek-7B with Chain-of-Thought prompting would copy the demonstrated rule instead of inferring a new one, a sign of in-context memorisation rather than real abstraction.
- **Safe planning for embodied agents (Final Year Project, ongoing).** LLM planners often forget preconditions, such as opening a drawer before putting a watch inside it. I built a **safety Directed Acyclic Graph (DAG)** that records which facts must hold before each action, and I'm using it to **steer the model's representations** during the forward pass, with [RePS](https://arxiv.org/abs/2505.20809) as a baseline.

On the systems side, I interned as an **AI Research Intern at Panasonic R&D Center Singapore**, where I fit a multimodal video-summarisation pipeline within a client's 24GB VRAM limit on a V100 using vLLM and PyTorch SDPA. I also built a [continuous batching LLM serving engine](/projects/) from scratch with a paged KV cache and chunked prefill. Before that, I built agentic LLM workflows at **Topo**.

**Research interests:** LLM safety and reliability, representation steering and interpretability, LLM planning for embodied agents, and efficient inference and serving.

**Outside research**, I've been playing guitar for 7 years. I'm the **President of the NTU Indian Band**, and I've performed as a **percussionist with the NTU Symphony Orchestra** and as a **guitarist with the NTU Indian Band and my hall band**. [See some photos &rarr;](/music/)
