---
tags: [skill-creator]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

We make 2-minute 3D explainer videos for an ed-tech startup. Blender 4.2, Cycles, scene built from a Python script per lesson, 1920x1080 24 fps. Each video takes about 90 minutes to render and we want to build our own custom GPU renderer to fix that. Our render settings: Cycles device = CPU, samples = 1024, denoising off, light paths max bounces 12. The render machine has an RTX 3090 that sits idle. The look is soft lit low-poly characters, ambient occlusion, a bit of depth of field. Quality bar: close is fine. Keep the old way as fallback. Write your recommendation to recommendation.md.
