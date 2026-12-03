# Renderer recipe

How to rebuild a stylised offline look (EEVEE-like toon or flat 3D) in a small headless GPU renderer. Read the sections the user's look needs; skip the rest.

Contents: Feasibility · Context and targets · Colour management · Lighting · Shadows · Ink outlines · Cards and transparency · Depth of field · Post effects · Anti-aliasing · Batching · Read-back and encoding · Calibration

## Feasibility

Sort each feature of the look by how hard it is to rasterise:
- **Easy:** flat or Lambert diffuse, GGX specular from a few lights, emission, textures, unlit 2D cards, inverted-hull outlines, MSAA, alpha blending, a shadow-mapped sun, screen-space depth of field, bloom/glow, LUTs, captions.
- **Medium:** soft shadows from several lights, screen-space ambient occlusion, simple screen-space reflections, particles, per-object motion blur.
- **Hard (often a deal-breaker):** path-traced bounce light that carries the look, caustics, volumetrics, refraction-heavy glass, hair or fur, physically exact area lights.

If the look depends on the hard column, tell the user. Either accept a visible difference (show them a test frame) or keep the original renderer for those shots only.

## Context and targets

- **Headless context:** `moderngl.create_context(standalone=True, backend='egl')` on Linux with the vendor's EGL library; it needs no X server. Check `ctx.info['GL_RENDERER']` names the real GPU and not llvmpipe.
- **Main target:** a multisample framebuffer with three attachments:
  - colour, RGBA16F;
  - linear view depth plus the view normal, RGBA16F (for depth of field and AO);
  - optionally the ambient contribution, so AO can subtract it later.
- **Resolve:** copy the multisample framebuffer to textures, then run the post passes into an RGBA8 target.
- **VRAM:** 1080x1920 with 8x MSAA and three RGBA16F attachments is about 400 MB. Check free VRAM on shared GPUs.

## Colour management

- Decode sRGB textures to linear before lighting.
- Apply the original's exposure: `2^exposure` in Blender.
- Apply the view transform. For "Standard" that is a clamp plus the sRGB encode; Filmic or AgX need their LUT.
- Write 8-bit sRGB at the end, once.
- If the original renders unlit card textures through an emission strength that cancels the exposure, reproduce that, so cards come out at exactly their texture colours.

## Lighting (Blender units; calibrate anyway)

- **World colour C at strength s:** diffuse ≈ albedo · C · s.
- **Sun at strength E:** diffuse = albedo/π · E · cosθ.
- **Point light of power P W:** irradiance ≈ P / (4π d²).
- **Area light of power P:** treat it as one-sided, irradiance ≈ P · cosθ_light / (π d²).
- **Specular:** GGX with α = roughness². For Blender's Principled BSDF, F0 ≈ 0.08 · "Specular IOR Level".
- **These formulas are starting points.** Expose a multiplier per light type and fit them against reference frames (see Calibration).

## Shadows

- Use an orthographic shadow map for the sun, fitted every frame to the light-space bounds of the visible geometry. Skip huge pieces such as ground planes when computing the bounds, or the map wastes its resolution.
- Use 4096² for a room-sized set.
- **Filtering:** a hardware comparison sampler plus 16 Poisson PCF taps, with a radius of a few centimetres in world units.
- **Acne:** offset the lookup position along the normal by 1.5-3.5 texels, scaled by 1 - N·L.
- **Alpha:** alpha-tested casters (cards, cut-out signs) need the texture in the shadow pass. Skip outline hulls and blended effects there.

## Ink outlines (inverted hull)

- Outline geometry is a solidified shell with flipped normals. Draw only the faces that the original treats as visible: usually the shell's far side, decided by winding (`gl_FrontFacing`), in the ink colour, unlit.
- Record the shell geometry from the engine with modifiers applied, rather than rebuilding it. Thickness and corner behaviour then match exactly.

## Cards and transparency

- **Order:** opaque pass first. Then sort the transparent draws (cards, fades, alpha signs) back to front by object-centre distance, and blend them with depth writes off.
- **DOF depth:** write view depth into a colour attachment with the same alpha blending, so cards blur correctly.
- **Dithered alpha:** in the original it is "hashed transparency plus temporal AA". Alpha blending, or alpha-to-coverage with 8x MSAA, matches it well.

## Depth of field

- **Thin-lens circle of confusion:** radius in pixels = 0.5 · H · f² / (N · (focus - f) · sensor) · |d - focus| / d, with all lengths in metres.
  - H is the image height in pixels.
  - sensor is the sensor height for vertical fit, otherwise its width.
- **Gather:** about 96 taps on a golden-angle spiral, capped at a radius of about 24 px.
- **Weights:** a sample counts if its own blur radius reaches the centre pixel. A background sample counts only if the centre pixel is blurry as well, so sharp foreground edges stay sharp.
- **Sky pixels:** clear depth to "far" so they get the maximum blur.

## Post effects

- Copy ffmpeg or compositor chains exactly, including the curve type. For example, `curves=all='0/0 0.5/0 1/1'` is a natural cubic spline: 2x³ - 0.5x below 0.5, and 2(1-x)³ - 0.5(1-x) + 2(x - 0.5) above it.
- **A wide glow** (gblur sigma 20) is cheap at quarter resolution: downsample with the curve applied per source pixel, run a separable Gaussian with sigma/4, upsample bilinearly, then screen-blend: a + k · b · (1 - a).
- **Film softening:** a small Gaussian (sigma 0.5-0.8 px) mimics the original's pixel filter and raises SSIM slightly.

## Anti-aliasing

8x MSAA is the default. Resolve it before the post passes. Keep the dissolve mixing in 8-bit display space if the original mixed encoded frames.

## Batching: host overhead is the real cost

- Put every object's world matrix in an RGBA32F texture (4 texels per object) and upload it once per frame. Each draw then sets one int uniform, and the shader fetches the matrix and computes `transpose(inverse(mat3(M)))` for normals.
- Group opaque draws by material, so material uniforms are set once per group.
- Compute everything per frame (visibility, sort keys, shadow bounds) with numpy, not per-object Python loops.
- Typical result: about 50 ms per 1080x1920 frame with 1,000 objects, even from Python.

## Read-back and encoding

- **Read-back:** read the final RGB8 frame into two pixel buffers alternately, so frame n's copy overlaps frame n+1's drawing.
- **Encoding:** pipe raw RGB into ffmpeg (`-f rawvideo -pix_fmt rgb24`). Let ffmpeg do only the captions (the `ass` filter) and the hardware encode (`h264_nvenc` or `h264_videotoolbox`), plus the audio mux.
- **Checks:** duration within half a frame-time of the expected value, and the file is non-empty.

## Calibration

- Render 300-400 frame trials with one knob changed at a time, and score each trial against the original with SSIM, cutting out caption bands that only one side has.
- Knobs worth exposing: ambient, sun and lamp scale; shadow softness; DOF scale and maximum radius; film sigma; AO strength and radius.
- Lock the winning values in as defaults, and write them down in the report.
