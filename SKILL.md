---
name: fast-video-render
description: Make a slow automated video pipeline render 10-30x faster, by finding the cheap fix first and, when the renderer itself is the bottleneck, replacing it with a small custom GPU renderer that redraws the same scene from recorded per-frame state, with the original kept as automatic fallback. Use this whenever someone says their programmatic or template videos (Shorts/TikTok/Reels, explainers, animated stories, data or motion-graphics videos made by code) take too long to render; mentions Blender EEVEE/Cycles, headless Chrome/three.js/canvas screenshots, Remotion, Unity or After Effects renders being the bottleneck; wants to "build our own renderer", "rewrite Blender in Rust/C++", or batch-produce many videos a day on one GPU. Always starts by asking the user intake questions before writing any code.
---

# Fast video render

Goal: cut the render time of an automated video pipeline by 10-30x, without changing how videos are authored and without a visible quality drop. If a cheaper fix gets there, use it instead; if the speed-up isn't worth it, say so.

For reference, here is what this method achieved once, on one specific pipeline: a 3D toon Shorts pipeline (Blender EEVEE; 2D character cards in 3D sets, ink outlines, depth of field, glow; 70 s at 1080x1920). Use it to judge what's possible. It is not an estimate for anyone else's pipeline (see "Talking to the user" below).

| Stage | Before | After |
|---|---|---|
| Browser export of per-frame character images | 9.1 min | 2.5 min (6 pages in parallel, identical output) |
| Final render | 69 min (2.0 s/frame) | 2.5 min (18 ms record + 52 ms draw per frame) |
| Quality vs. the originals | n/a | SSIM 0.94 mean, luma within 0.3/255 |

The original renderer stayed as an automatic fallback. The sections below are the method, in order. Each one says why it matters, so you can adapt it to pipelines that look nothing like that one.

## Talking to the user

- **Estimate from their own numbers only.** Base every estimate on the user's own numbers: per-frame times from their video length and fps, and the stage timings you measure. Leave the reference table and the pitfall percentages out of what you send the user. Even labelled as an example, they anchor the estimates next to them. Until something is measured, give ranges, say what each one depends on, and say they are unmeasured.
- **Size the reply to the decision.** Match the user's register:
  - a casual one-liner gets a short reply: the 3-5 questions that change the plan most, plus the probe;
  - a full written plan only when they ask for one, kept as short as the decision allows;
  - lead with the cheapest likely fix, and put details in appendices.

  A 600-line plan for what may be a one-day fix wastes their time.
- **Report what you actually tested.** Say exactly what was run and where. Don't claim a script works on their setup until it has run there.
- **Explain the method in your own words.** Don't tell the user what "the skill" says or insists on. They asked for a fast pipeline, not for a description of your instructions, and reasons convince where rules don't.
- **Promise nothing before measuring.** Until the breakdown exists, say what the speed-up depends on ("if most of the 50 minutes is drawing, 10x is realistic; if it's encoding, the fix is cheaper and the gain smaller"). Don't open with "very likely 10x".
- **Don't narrate your session.** Ask your questions as a normal reply ("Before I start, a few questions:"), not with remarks about what you can or can't do in this conversation.

## 0. Ask first, before anything else

When you start this for a new project or a new user, ask the intake questions before measuring, planning in detail, or writing code. A renderer built on a wrong assumption (the look needs path tracing, the scene lives in hand-made files, there is no GPU) costs days. The answers also decide whether a custom renderer is the right tool at all.

Use the AskUserQuestion tool when it's available (2-4 options per question, your recommendation first). Otherwise use a short numbered list. Skip any question the conversation or the repo already answers, and say which answers you took from where. If the answers can't come before you have to reply, write down your assumptions, stop at a plan plus the open questions, and don't build.

The intake questions:
1. **Pipeline.** What makes the frames today: Blender EEVEE/Cycles, headless Chrome (three.js, canvas, CSS), Remotion, After Effects, Unity/Unreal, or ffmpeg filters only? Where does each video's scene come from: code or data that builds it on every run, or hand-made project files?
2. **Numbers and the real goal.** Video length, resolution, fps; current time per video, and per stage if known; videos per day; the deadline per video. Is the goal faster turnaround per video, or more videos per day? Check the arithmetic: if the daily volume already fits in a day, ask what actually hurts (latency, the cost of the machine, wanting more volume later). The answer changes the cheapest fix.
3. **Hardware.** Where do renders run (GPU model and VRAM, shared or dedicated machine, headless server or desktop, OS)? May we install packages there?
4. **The look.** What has to survive: lighting and shadows, outlines, transparency, depth of field, glow/bloom, motion blur, reflections or bounce light, particles, text and captions? Ask for 2-3 reference frames or a finished video.
5. **Quality bar.** Pixel-identical, "a viewer can't tell", or "close is fine"? Are there elements that must match exactly (logos, text, brand colours)?
6. **Risk.** Must the old renderer stay as a fallback? Who checks the first videos? May existing production scripts be edited, or only new ones added?
7. **Constraints.** Language or stack preferences, licences (Blender scripts are GPL), where the code should live, anything off-limits (shared machines, other people's processes).

Why these: a custom renderer only pays off when (a) drawing frames, not authoring, exporting or encoding, dominates the time; (b) the look can be rasterised, with nothing essential that needs path tracing; and (c) the scene is defined by code or data you can replay. Questions 1, 2 and 4 settle those three.

## 1. Measure before you build

Time every stage of one real video: scene build or export, the per-frame scene update, the actual drawing, post effects, encoding, upload. Record GPU and CPU utilisation while it runs: an idle GPU, or cores sitting unused, point to cheap wins. Then profile inside the slowest stage. Report the breakdown to the user before proposing anything.

If you can't run commands on their machine yet, give them a small **read-only probe** to run and paste back. Keep it read-only: it never saves project files and never writes frames. It should:
- dump the render settings that usually explain slow renders (device, samples, outline method, motion blur, resolution, encoder);
- time the per-frame scene update separately from the drawing, on a handful of frames across the video;
- print GPU and CPU use while it runs.

This turns the first reply into progress instead of only questions.

Common findings, cheapest fix first:
- **Volume, not speed:** when the goal is more videos per day and one render leaves the GPU or CPU partly idle, render several videos at once (separate processes; mind VRAM and RAM). It needs no change to any video's output. Check this before speeding up a single video.
- **Wrong device or settings:** CPU rendering, a high sample count, denoising off, a larger resolution than needed, motion-blur steps. Fix the setting and measure again.
- **Per-frame update cost:** scene code that re-sets properties every frame, where each assignment triggers a full re-evaluation. In Blender, setting `hide_render` on every object each frame re-evaluates every modifier (the ink-outline solidify); in one pipeline that was about 30% of a 2 s frame. Assign only values that changed.
- **Serial stages that don't need to be serial:** per-frame browser exports and still generation. Split the frame range over processes or pages, then verify the output is identical.
- **CPU post and encoding:** use the hardware encoder (h264_nvenc, h264_videotoolbox, VAAPI/QSV) and move filters to the GPU.

**Decision gate.** Build a custom renderer only if, after the cheap fixes, the remaining time is in drawing, the look passes the feasibility check (references/renderer-recipe.md, "Feasibility"), and the gain is worth the work. Otherwise ship the cheap fixes and stop. That is a good outcome, not a failure.

**Effort, honestly:**
- Give a range and say what drives it: how many look features must be matched, how fast the engine's state can be recorded, how many videos to verify.
- Count verification and adoption (parity on two or more videos, the blind check, the wrapper, the first production weeks). They are often half the work.
- Don't borrow durations from other projects. When unsure, give the longer end.

## 2. Architecture: record, don't rewrite

Keep the existing scene code as the only source of truth. Add a **recorder** that runs that code for each frame without rendering, and a small **GPU renderer** that redraws what it recorded.

- **Recorded once:** geometry with modifiers applied (outline hulls, bevels), materials as parameters (base colour or texture, roughness, specular, emission, alpha mode), image paths.
- **Recorded per frame:** object transforms (only the ones that changed), visibility, material values that animate (fades, flashes), lights, camera (matrix, FOV, focus distance, f-stop), per-frame textures (2D character cards), and both states of a dissolve with its weight.

Why this shape: authors keep their tools, and every new video works without porting any scene code. The original renderer stays a drop-in fallback and the reference you verify against. Re-implementing the scene logic in the new renderer would fork the project and break with the next video.

**The recorder must be fast,** or it becomes the new bottleneck:
- Read all transforms in one bulk call and apply parents in numpy. In Blender, `bpy.data.objects.foreach_get('matrix_basis', buf)` is under 1 ms for 1,000 objects; looping over `matrix_world` per object, or evaluating the scene, takes hundreds of ms.
- Never force a full scene evaluation per frame unless the scene really has keyframes or drivers. Check for them, and use the slow exact path only then.
- Every ~100 frames, compare your own computed matrices with the engine's evaluated ones and fail loudly if they differ.

references/engines.md has recorder notes per engine (Blender, browser/three.js, Remotion, game engines, After Effects).

## 3. The renderer

Write a small raster renderer that runs headless on the GPU. A sensible default is Python with moderngl on EGL: it needs no display and works on NVIDIA, AMD and Intel. wgpu (Rust or Python) and headless WebGL work too.
- The GPU does the drawing, so the host language barely matters once draw calls are batched. Don't rewrite in Rust or C++ for speed before profiling.
- Match the original's look one feature at a time, simplest first.
- The recipes are in references/renderer-recipe.md: colour management, light units, shadows, ink outlines, cards and transparency, depth of field, glow, anti-aliasing, draw batching, read-back and encoding.

Build order: one still of a simple shot, compared side by side with the original, then the full video, then tuning. Profile early. Per-draw host overhead is usually what dominates, not the GPU.

## 4. Verify parity: numbers and eyes

- **Compare every frame.** Render the same video both ways, with the same overlays and encode settings, and compare all frames:
  - SSIM per frame (mean, 5th percentile, minimum);
  - PSNR;
  - VMAF, if ffmpeg has libvmaf;
  - mean brightness and colour difference;
  - a flicker check (whether the new render adds frame-to-frame shimmer);
  - the 5 worst frames side by side, with an amplified difference image.

  references/quality-diff.md has the exact ffmpeg commands and how to read each number. Calibrate against a noise floor (two renders by the original renderer that look identical): PSNR and VMAF read low for re-renders even when nobody can see a difference.
- **Bars:**
  - **Primary:** close to the noise floor: SSIM mean within about 0.02 of what two original renders score against each other.
  - **Absolute fallback:** SSIM ≥ 0.93 between two h264 encodes is acceptable only together with clean worst frames and a passed blind A/B check. The reference project scored 0.94 and passed by eye.
  - **Brightness:** mean luma within 1/255.
  - **Worst frames:** none shows something a viewer would notice (a missing object, wrong text, a broken transparency).
  - **When the bar is "viewers must not be able to tell":** run a **blind A/B check**. Show 2-3 people pairs of short clips on a phone, in random order, and ask which is the original. Near-chance answers pass.
  - **Check the noise floor itself:** look at its worst frames before using it as the bar. If the two "identical" original renders already differ visibly, pick a tighter pair (same samples, a different seed, or encode only).
- **Tune with short trials** of 300-400 frames, one or two knobs at a time (ambient or sun scale, slight film softening, DOF strength). Keep a change only if it raises SSIM. SSIM barely sees low-frequency shading such as ambient occlusion or bounce light, so judge those by eye and don't chase them with SSIM.
- **Check at least two different videos** (different sets and effects) before adopting. A renderer tuned on one video can hide a missing feature that only the next one uses.

## 5. Adopt safely

- **One command** that builds, records, renders and checks the result (file exists, frame count, duration), then prints a single `DONE <file>` line. On any failure it prints why and runs the original renderer by itself.
  - Work out the expected frame count and duration from each job (its length × fps), never from constants.
  - Retry the fast path at most once, and only for transient errors (out of memory on a busy GPU). A systematic failure goes straight to the original renderer.
- **Keep the original renderer** scripts working, and log which renderer made each video.
- **Update** the runbooks, scheduled jobs and status tooling, which may look for frame files that no longer exist. Tell reviewers which known differences to expect.
- **Keep the fallback** for the first weeks. Spot-check the first production videos.
- **Fallback vs. deadline:** if videos have a deadline, check that the fallback path can still meet it. If the original renderer is too slow for that, fall back per shot or per frame range (re-render only what failed), or keep a parallel warm fallback. Otherwise tell the user plainly that a fallback video will be late but correct.

## 6. Report

Report to the user in this shape, so they can decide quickly:
1. A table of stage, before and after time, for one real video, and the total, plus videos per day if volume is the goal. Mark measured and estimated numbers differently.
2. **The quality difference between the two renders.** Users decide on this, so give it properly, in the format of references/quality-diff.md ("Quality difference report"):
   - a metrics table for each video compared: SSIM mean, 5th percentile and minimum; PSNR; VMAF if available; brightness and colour difference; flicker;
   - one plain sentence on what the numbers mean ("a viewer can't tell" / "visible on close inspection in X" / "visibly different in Y");
   - the worst frames side by side with their difference images;
   - an A/B side-by-side video the user can watch.

   Never just say "looks the same".
3. Known differences, and whether they're worth more work.
4. What changed in their pipeline, how the fallback works, and what still needs their decision.

## Pitfalls we hit, and how to avoid them

- **Render time was mostly scene updates, not drawing.** Profile the engine's own per-frame overhead before blaming the renderer.
- **Matrix layout.** Bulk-read matrices are column-major. Validate against the engine on a sample of frames rather than trusting your transpose.
- **Image orientation.** GL reads rows bottom-up. Flip once, in the last pass, and check the first still for upside-down text.
- **Colour.** Textures are sRGB, lighting is linear. Apply exposure, the view transform and the sRGB encode exactly once, at the end.
- **Outline hulls.** Inverted-hull ink depends on face winding. If outlines cover the whole object, invert the facing test.
- **Dissolves.** If the original mixes two rendered states and then applies glow, mix in the same space and in the same order.
- **Copying an ffmpeg filter onto the GPU.** Copy its exact curve: ffmpeg's `curves` filter defaults to a natural cubic spline, not straight lines. Then compare the GPU result against the ffmpeg result on one frame.
- **Parallel exports.** Card or asset IDs collide between workers. Give each worker its own ID range and remap afterwards, then diff the merged output against a serial export once.
- **Shared GPU boxes.** Put renders behind a lock file, kill only your own processes, and check free disk before writing frames.
