---
tags: [skill-creator]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

I already answered your intake questions, here they are, so please go straight to a written plan and save it as plan.md.

Context: we generate data-story videos (bar chart races, map animations) for a news site. A Node script opens each frame in headless Chrome with Puppeteer, the scene is a three.js + D3 page driven by a JSON file per video, and we call page.screenshot() for every frame, then ffmpeg (libx264) stitches PNGs. 1920x1080 at 30 fps, 90-second videos, about 35 min each, we need 20 a day on one Linux server with an NVIDIA T4 (16 GB), we can install anything. The look: flat shading, no shadows, lots of text labels and SVG-like lines, one soft glow on highlighted bars. Quality bar: viewers must not notice a difference, text must be identical. Keep the current pipeline as fallback. We prefer TypeScript/Node. We have not measured anything per stage yet.
