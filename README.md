# fast-video-render

A Claude Code skill for making slow **automated video pipelines** render 10–30× faster. It covers code-made Shorts, explainers, animated stories, data videos and motion-graphics templates.

It works in this order:
1. **Asks you first.** Before touching anything it asks what renders your frames, how scenes are defined, what the look must keep, your quality bar, your hardware, and whether the old renderer stays as a fallback.
2. **Measures before it builds.** It times every stage of one real video. Often the fix is cheap: wrong device or samples, per-frame scene-update overhead, serial exports, CPU encoding. Sometimes no custom renderer is needed at all.
3. **Records, doesn't rewrite.** When drawing really is the bottleneck, it keeps your existing scene code as the source of truth. It records each frame's state (geometry, transforms, materials, lights, camera) without rendering, and redraws that state with a small headless GPU renderer (for example moderngl on EGL, wgpu, or WebGL).
4. **Measures the quality difference properly.** It compares every frame of the old and new renders, on at least two different videos:
   - per-frame SSIM, PSNR and VMAF, calibrated against a noise floor;
   - brightness and colour drift, and flicker;
   - the worst frames as old | new | amplified difference;
   - an A/B side-by-side video.

   It ends with a plain verdict: "a viewer can't tell", "visible on close look", or "visibly different".
5. **Adopts safely.** It gives you one command with automatic fallback to your original renderer, and logs which renderer made each video.

## Result it is based on

One 70-second 1080×1920 3D toon Short, rendered with Blender EEVEE (2D character cards in 3D sets, ink outlines, depth of field, glow):

| Stage | Before | After |
|---|---|---|
| Per-frame character image export (headless browser) | 9.1 min | 2.5 min |
| Final render | 69 min | 2.5 min |
| Quality vs. original | — | SSIM 0.94, luma within 0.3/255; PSNR 23 dB and VMAF 75, which is why the skill calibrates against a noise floor; a viewer can't tell side by side |

The original renderer stayed as an automatic fallback.

## Install

Copy this folder to your skills directory:

```bash
# for one project
mkdir -p .claude/skills && cp -R fast-video-render .claude/skills/
# or for all your projects
mkdir -p ~/.claude/skills && cp -R fast-video-render ~/.claude/skills/
```

Then describe your problem to Claude, for example: *"my Blender Shorts take 50 min each to render, can we make it 10x faster?"*

## What's inside

- `SKILL.md`: the method (intake questions, measuring, architecture, verification, adoption, reporting, pitfalls).
- `references/renderer-recipe.md`: how to rebuild a stylised offline look on the GPU: colour management, light units, shadows, outlines, transparency, depth of field, glow, batching, read-back and encoding, calibration.
- `references/quality-diff.md`: the ffmpeg commands for every quality metric, the difference images and the A/B video, how to read the numbers for re-renders, and the report template.
- `references/engines.md`: how to record per-frame state from Blender, headless browser/three.js, Remotion, game engines, After Effects and ffmpeg pipelines.
- `evals/`: test prompts and checks. Run them with `claude plugin eval .` (Claude Code 2.1.269+).

The skill holds instructions only, with no bundled code. Every pipeline is different, so Claude writes the recorder and renderer for yours after asking its questions.

## License

MIT
