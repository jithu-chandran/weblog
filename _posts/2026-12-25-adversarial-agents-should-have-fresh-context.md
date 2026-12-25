---
title: "Adversarial & Judge agents should have fresh context"
date: 2026-12-25 22:09
---
***TL;DR: While using multi-agentic configurations in tasks requiring decision-making, having fresh non-contaminated (with reasoning from other agents) context significantly improves performance.***

These two papers ([Paper 1](https://neurips.cc/virtual/2026/loc/sydney/168137) & [Paper 2](https://arxiv.org/abs/2610.10608)) explore agent configurations for conducting Security Operations Center (SOC) investigations. The authors' initial experiments showed mixed results across five standard configurations that they explored: Direct-Prompt, ReAct, Self-Consistency, Self-Refine and CoVe. They also observed that a significant number of correct decisions were incorrectly flipped when the adversarial agent had access to the primary agent's reasoning context.

Hence, they proposed AIDA (Adversarial Investigation and Dialectical Analysis), which has three principal agents: Strategist, Adversary and Judge. The agents see each other's evidence and decisions only through a shared, append-only ledger, and have no access to each other's reasoning. This significantly improved performance, raising the F1 score from 0.6 to 0.95 and cutting the false negative rate from 40.45% to 3.1%. The authors attribute this to each agent performing its role independently, without being biased by the others' reasoning.

The approach is inspired by the dialectical triad in philosophy: Thesis (Strategist), Antithesis (Adversary) and Synthesis (Judge).
