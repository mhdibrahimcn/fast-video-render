---
type: llm
focus: trace
weight: 1
---

plan.md's wrapper derives the expected frame count/duration from each job (not hard-coded constants) and sends systematic failures straight to EEVEE (at most one retry of the fast path).
