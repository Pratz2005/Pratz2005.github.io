---
layout: page
title: Safety DAG steering for LLM planning
description: Final Year Project (ongoing). Steering LLM planners so they stop dropping preconditions in embodied, safety-critical tasks.
importance: 1
category: research
---

**Advisor:** [Prof. Arvind Easwaran](https://personal.ntu.edu.sg/arvinde/), College of Computing and Data Science, NTU

**The problem.** When LLMs plan long-horizon tasks for embodied agents, they often make the same kind of mistake: they forget preconditions and existential constraints. A planner can forget that a drawer must be open before an agent puts a watch inside it, which leads to unsafe actions like trying to place the watch in a closed drawer. The model needs a notion of **precedence**: some facts must hold before an action can happen.

**Approach.**

- I introduced a **safety Directed Acyclic Graph (DAG)** that records which facts must hold before each action.
- I'm developing **representation-engineering steering techniques** that use the safety DAG to steer the LLM during the forward pass, so it does not drop relevant facts in the first place.
- As a baseline, I use **RePS** ([Wu et al., 2025](https://arxiv.org/abs/2505.20809)). I build preference pairs from plan descriptions, one complete and one missing facts that the safety DAG catches, and train a RePS steering direction to compare against. RePS's reference-free, bidirectional objective fits this setting well, because the original model is itself the source of the omissions.

**Status.** Ongoing. A paper is in preparation; see [publications](/publications/).
