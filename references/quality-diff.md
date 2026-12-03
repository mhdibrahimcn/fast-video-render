# Measuring the quality difference between two renders

The user has to decide whether the new renderer is good enough. Give them numbers they can trust and pictures they can check. These are the commands that worked and how to read each result.

## Setup that makes the comparison fair

- **Same video, both ways:** same frames, same resolution, same overlays (captions, watermarks) and the same encode settings. Otherwise you measure the encoder or the captions, not the renderer.
- **Better still: compare before encoding.** If both pipelines can write lossless frames (PNG) or lossless video for a test range, compare those as well. They show the renderer's own difference, without compression noise.
- **Line the frames up:** same frame count, and timestamps reset on both inputs: `settb=AVTB,setpts=PTS-STARTPTS`. A one-frame offset ruins every metric.
- **Overlay on one side only:** if one render has an overlay the other lacks, crop that band out of both before comparing.

In the commands below, A is the original render (the reference), B is the new one, and `$OUT` is a work folder.

## Metrics

```bash
# SSIM per frame (0..1, 1 = identical structure) + PSNR (dB) in one pass
ffmpeg -i B.mp4 -i A.mp4 -lavfi \
 "[0:v]settb=AVTB,setpts=PTS-STARTPTS[b];[1:v]settb=AVTB,setpts=PTS-STARTPTS[a];[b][a]ssim=stats_file=$OUT/ssim.log" -f null -
ffmpeg -i B.mp4 -i A.mp4 -lavfi \
 "[0:v]settb=AVTB,setpts=PTS-STARTPTS[b];[1:v]settb=AVTB,setpts=PTS-STARTPTS[a];[b][a]psnr=stats_file=$OUT/psnr.log" -f null -

# VMAF (0..100, perceptual), only if `ffmpeg -filters | grep vmaf` shows libvmaf
ffmpeg -i B.mp4 -i A.mp4 -lavfi \
 "[0:v]settb=AVTB,setpts=PTS-STARTPTS[b];[1:v]settb=AVTB,setpts=PTS-STARTPTS[a];[b][a]libvmaf=log_fmt=json:log_path=$OUT/vmaf.json" -f null -

# Brightness and colour per frame (Y = brightness, U/V = colour), for each video
ffmpeg -i A.mp4 -vf "signalstats,metadata=print:file=$OUT/statsA.txt" -f null -
ffmpeg -i B.mp4 -vf "signalstats,metadata=print:file=$OUT/statsB.txt" -f null -

# Flicker: mean frame-to-frame change in each video. Compare B's average with A's.
ffmpeg -i A.mp4 -vf "tblend=all_mode=difference,signalstats,metadata=print:key=lavfi.signalstats.YAVG:file=$OUT/flickA.txt" -f null -
ffmpeg -i B.mp4 -vf "tblend=all_mode=difference,signalstats,metadata=print:key=lavfi.signalstats.YAVG:file=$OUT/flickB.txt" -f null -
```

Parse the logs with a few lines of Python: the `All:` field per frame from `ssim.log`, `psnr_avg` from `psnr.log`, and YAVG, UAVG and VAVG from the stats files. Report:
- **SSIM:** mean, 5th percentile, minimum, and the frame numbers of the 5 worst.
- **PSNR:** mean, and minimum frame.
- **VMAF:** mean and minimum, when available.
- **Brightness:** mean Y difference, B minus A, in /255 levels. Colour: mean U and V differences.
- **Flicker:** B's mean frame-to-frame change against A's. B's being much higher means shimmer or popping that A doesn't have.
- **Frames below threshold:** the percentage of frames below your SSIM bar, e.g. 0.90.

## Pictures

```bash
# worst frame N: A | B | difference amplified 4x (black = identical)
ffmpeg -i A.mp4 -i B.mp4 -filter_complex \
 "[0]select='eq(n\,N)',setpts=N[a];[1]select='eq(n\,N)',setpts=N[b];[a]split[a1][a2];[b]split[b1][b2];\
  [a2][b2]blend=all_mode=difference,lutrgb=r='min(val*4,255)':g='min(val*4,255)':b='min(val*4,255)'[d];[a1][b1][d]hstack=inputs=3" \
 -frames:v 1 $OUT/worst_N.png

# A/B video to watch: the original on the left, the new one on the right
ffmpeg -i A.mp4 -i B.mp4 -filter_complex "[0:v]scale=iw/2:-2[a];[1:v]scale=iw/2:-2[b];[a][b]hstack[v]" \
 -map "[v]" -map '0:a?' -c:v libx264 -crf 20 -c:a copy $OUT/ab_side_by_side.mp4   # quote 0:a? (zsh globs it)
```

Look at the worst frames yourself before reporting. Name what differs ("box sides are lighter", "outline 1 px thicker", "missing smoke"), not only how much.

## How to read the numbers

**Calibrate first, because absolute thresholds mislead here.** PSNR and VMAF were built for compression artefacts. A re-render differs in sub-pixel edge positions, anti-aliasing and soft shading, and those metrics punish that hard even when the frames look the same.

Measured on one stylised 3D toon video whose two renders a viewer couldn't tell apart side by side:
- SSIM mean 0.938, worst frame 0.89;
- PSNR mean 23.2 dB, worst 20.1;
- VMAF mean 75, worst 44;
- brightness within 0.3/255.

Judged by compression standards, those PSNR and VMAF numbers would say "visibly different". They were wrong.

So measure the **noise floor** first. Make two renders with the *original* renderer that a viewer would call identical, for example different sample counts or seeds, or the same frames encoded twice at different settings. Compute the same metrics between them. Then judge the new renderer against that floor and against the pictures, not against generic thresholds.

Rules of thumb for stylised re-renders of the same animation (two h264 finals), checked against that floor:

| Metric | "a viewer can't tell" | "visible if you look closely" | "visibly different" |
|---|---|---|---|
| SSIM mean | within ~0.02 of the floor; or ≥ 0.93 with clean worst frames and a passed blind A/B check | further below the floor; 0.90–0.93 | < 0.90 |
| SSIM worst frame | ≥ 0.87 and the picture shows no missing or wrong object | 0.82–0.87 | < 0.82, or any missing or wrong object |
| PSNR, VMAF | within a few dB or points of the floor | clearly below the floor | far below the floor, with visible defects in the worst frames |
| Brightness/colour difference | ≤ 1/255 | 1–3/255 | > 3/255 |
| Flicker, B vs A | within 10% | 10–30% higher | > 30% higher |

Use PSNR and VMAF mainly *relatively*: to compare two candidate settings, or to find the worst frames. For compression-style comparisons (the same render encoded two ways), the usual readings apply again: VMAF of about 93 or more is usually treated as transparent, and a gap of about 6 points is often cited as just noticeable.

Limits to keep in mind:
- SSIM and PSNR punish slight blur and one-pixel shifts that viewers ignore, and they barely notice soft, wide shading differences (bounce light, ambient occlusion) that viewers do see.
- VMAF is closer to perception but was tuned on camera footage, not flat animation.
- None of them catches a missing object in a small area. That is why you look at the worst frames.
- **The verdict comes from the pictures and the A/B video. The numbers back it up and make it repeatable.**

## Blind A/B check, for "viewers must not be able to tell"

- **Clips:** pick 6-10 short pairs (3-5 s) that cover the worst frames and the busiest shots.
- **The test:** show each pair on a phone, the way viewers watch, in random left/right order, to 2-3 people who didn't build it. Ask which one is the original.
- **Reading it:** around 50% correct means nobody can tell. Consistently right answers mean they can. Ask what gave it away, and add that to "known differences".

## Quality difference report

Use this layout every time:

```
Quality difference: <new renderer> vs <original>, <video names>
| Video | SSIM mean | SSIM p5 | SSIM min (frame) | PSNR mean | VMAF mean | ΔY | ΔU/ΔV | Flicker B/A |
|---|---|---|---|---|---|---|---|---|
| ... |
Verdict: <one sentence in plain words, e.g. "A viewer can't tell; on close inspection box sides are slightly lighter.">
Worst frames: <images, each with A | B | diff>
Watch: <path to the A/B side-by-side video>
Known differences: <list, each with "worth fixing?" yes/no and why>
```

Put the measured numbers in the table, and label anything estimated as an estimate.
