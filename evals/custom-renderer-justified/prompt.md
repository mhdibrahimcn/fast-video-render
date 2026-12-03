---
tags: [skill-creator]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Answers to your intake questions are below; please write the plan to plan.md.

We render 45-second 1080x1920 cartoon Shorts with Blender 4.5 EEVEE on a headless Linux box with an RTX 3060 (12 GB, only our jobs). A Python script builds each scene from a JSON story file every run (props, sets, lights, camera moves; characters are 2D PNG cards on planes). Look: toon shading, inverted-hull ink outlines (solidify), soft sun shadows, depth of field, a glow pass in ffmpeg, burned captions. We already did the cheap stuff: GPU, 16 samples, no motion blur, nvenc encoding, and we profiled: 1,350 frames take 41 minutes, and 1.5 s of the 1.8 s per frame is inside EEVEE's render call; the per-frame Python update takes 0.3 s. We need each video ready within 10 minutes of the script finishing (news-driven). Quality bar: viewers must not be able to tell. Keep EEVEE as automatic fallback. Python is preferred. The scene scripts may be edited but we'd rather not.
