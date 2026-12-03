# Recorder notes per engine

How to get per-frame drawable state out of the pipeline the user already has. Treat the API details as things to check against the user's version, not guarantees.

## Blender (EEVEE / Cycles), scene built by Python

- **Hook point:** run the project's own scene-building script, but cut it just before its render loop (match a stable marker line), then append the recorder. The recorder calls the project's per-frame function (`apply(frame)` or a frame-change handler) and records state instead of rendering.
- **Geometry:** `obj.evaluated_get(depsgraph).to_mesh()` gives modifiers applied, which includes solidify outline hulls.
  - Triangulate with `loop_triangles`.
  - Read corner normals (`mesh.corner_normals` in 4.1+) and the active UV layer.
  - Sort triangles by material slot, and clamp slot indices (solidify `material_offset` can overflow).
  - Share meshes between objects keyed by (mesh data, modifier settings).
- **Transforms:**
  - `bpy.data.objects.foreach_get('matrix_basis', buf)` and `'matrix_parent_inverse'` in bulk, column-major.
  - Then world = parent_world · parent_inverse · basis, computed level by level in numpy.
  - Read visibility with `foreach_get('hide_render', ...)`. An object's `hide_render` doesn't hide its children, so read every object.
- **Avoid evaluation:** don't call `scene.frame_set()` or `view_layer.update()` per frame unless something has `animation_data` (keyframes or drivers). Check for it once.
- **Make helpers assignment-only:** guard the scene's show/hide helpers so they assign only on change. Every assignment tags the depsgraph, and a re-evaluation re-runs every modifier.
- **Materials:**
  - Parse the Principled BSDF inputs (base colour or linked image, alpha, roughness, specular level, emission), plus Emission-only shaders and named special materials (ink, cards).
  - Read `surface_render_method` (DITHERED or BLENDED) to decide the transparency path.
  - Cache node references per material.
- **Lights:** type, world position, direction (local -Z), energy, colour, and size or angle.
- **Camera:** world matrix, `angle_y`, `lens`, the sensor size for its fit, and DOF focus distance and f-stop.
- **Lazily created objects** (pools, cards made on first use): rescan when `len(bpy.data.objects)` changes.
- **Validate:** every 100 frames, compare your matrices with the evaluated `matrix_world`. Fail if the difference is above about 1e-3.
- **Measured:** about 18 ms per frame for 1,000-1,250 objects, versus 400-700 ms per frame with naive per-object reads and per-frame evaluation.

## Headless browser (three.js, canvas, CSS/HTML templates)

- **Often the real cost:** screenshot overhead (PNG encode, base64 over the DevTools protocol, one round trip per frame), not GPU drawing.
- **Cheap fixes first:**
  - Run Chrome with GPU flags on the GPU machine.
  - Render several frame ranges in parallel pages or processes.
  - Capture raw frames from inside the page (a WebGL `readPixels` into a binary channel, or WebCodecs/MediaRecorder where it's deterministic) instead of screenshots.
- **For three.js scenes:** the scene graph is already GPU-friendly, so recording means serialising object transforms, materials and camera per frame to JSON or binary. Or simply render offscreen in the same page at full speed and stream frames out. A separate renderer is rarely needed.
- **Determinism:** the page must render frame N the same regardless of what was rendered before it (no `Date.now()`, seeded randomness) before you can parallelise.

## Remotion (React)

- **Fix the settings first.** Use concurrency and parallel rendering, GPU-enabled Chromium flags, a smaller resolution for previews, and hardware encoding where available. Profile which components are slow (heavy SVG filters, big images, CSS blur) and simplify those.
- **When drawing really dominates** and the composition is mostly transforms of images or text, a custom compositor that replays recorded layer transforms per frame can be fast. It forks the authoring model, though, so weigh that carefully with the user.

## Game engines (Unity, Unreal, Godot)

- These are already real-time rasterisers. Look at the capture path (Recorder or Movie Render Queue settings, accumulation or anti-aliasing samples, path-tracing modes) and offscreen or headless rendering before building anything.
- A custom renderer almost never pays off here.

## After Effects / motion-graphics templates

- **aerender:** multi-frame rendering, disabling unused effects, lighter preview formats, and proxies.
- **Rebuilding AE effects** in a custom renderer is only realistic for simple template families (text, shapes, image moves). Confirm with the user before suggesting it.

## ffmpeg-only pipelines

- The cost is in filters and encoding. Move them to GPU filters or a hardware encoder, avoid repeated decode and encode between steps, and parallelise per clip.
