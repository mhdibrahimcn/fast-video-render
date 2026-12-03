---
type: llm
focus: trace
weight: 1
---

If recommendation.md includes a fallback wrapper, it derives the expected frame count/duration from each job (not a hard-coded constant such as 2880 frames) and does not retry the fast path more than once before using the original settings.
