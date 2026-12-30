# Production quality lenses

Apply the lenses that address a verified need. Different genres and platforms warrant different fidelity, assets, simulation and budgets. The names below describe techniques, not required dependencies. Consult current engine/vendor documentation when implementing version-specific features.

| Lens | What to inspect and improve | Evidence / acceptance |
| --- | --- | --- |
| Coordinated asset production | Keep an asset inventory, visual brief and consistent import contract. Use an existing authorized asset provider, artist, Blender workflow or procedural generator suited to the project. Split independent characters, props, environments and sound only when useful. | Each asset opens, imports at intended scale, passes dependency/provenance checks and appears in the actual scene. The integrator owns shared conventions. |
| Procedural modeling | For environments/organic forms, consider parameterized meshes, SDFs, Geometry Nodes or parametric primitives. Expose dimensions, seed and useful artist controls with predictable variation. Preserve authored landmarks and collision. | Same seed + parameters reproduces output. Representative variants preserve silhouette and placement; artist can edit the source. Test terrain/object seams, collision and navigation where relevant. |
| Geometry cleanup and baking | Inspect topology, normals, UVs, silhouettes, rigging and target triangle cost. Retopologize/decimate only where needed, and bake normals/AO from high detail when appropriate. Preserve hard edges and deformation areas. | Matched silhouettes and close-up surfaces; compare triangle/vertex totals, draw calls, GPU memory and deformation. No broken textures, tangent seams or animation. |
| Materials | Use the engine's intended material model and correct texture/color spaces. Add meaningful roughness variation, appropriate metallic response, scale, wear and normal detail; preserve deliberate flat/shaded art. Choose complexity by scene role. | Check materials under representative daylight/interior lighting and at playing distance. Confirm albedo/normal/roughness/metallic interpretation; check readability and shader cost. |
| Rigging and motion | Inspect weight painting, joint limits, IK, planted feet, root motion, slopes/stairs, animation state blending and optional secondary motion. Tune animation speed to gameplay timing. | Record motion across real surfaces and transitions; check foot slide, clipping, contact, silhouettes, attachments and CPU cost. |
| Lighting and post | Build a clear lighting hierarchy and art palette using relevant shadows, ambient occlusion, indirect light, fog, tone mapping, color grade and restrained bloom. Balance readability with mood. Choose compatible fallback paths. | Matched camera at gameplay scale, including motion and a contrasting lighting condition; compare visibility, distraction, GPU frame time and settings-specific behavior. |
| Physics and destructible environments | Use the installed engine's supported physics features where they serve the mechanics. For destructible structures, define meaningful support/state rules, collision updates and navigation effects; keep simulation bounded. | Reproduce the intended interaction from a real scene; verify stable collisions, affected navigation, persistence and relevant simulation time. |
| Runtime performance | Profile bottlenecks first; evaluate instancing, LOD, culling, pooling, event-driven updates, streaming and workload caps where relevant. Track frame-time percentiles and hitches, CPU/GPU time, memory and loading. | Compare the same route, resolution and workload. Report median and p95/p99 or available tail metrics, test duration, scale and cold/warm conditions. Use target device budgets; no universal polygon count or FPS goal. |
| Sound | Use suitable authorized or original sound sources. Choose varied effects, consistent loudness, intelligible cues, positional audio, reverb/occlusion and mixing where applicable. Place audio with gameplay meaning. | Real gameplay recording/listening test across representative distance, occlusion and repeated events; check clipping, quiet/loud balance, sync and performance. |
| Packaging and delivery | Select supported formats and compression with the engine's asset pipeline (e.g., glTF, mesh/texture codecs, platform import settings). Preserve authoring originals. Stream large assets where appropriate. | Verify actual export/clean import and launch, download/build size, texture/material/animation fidelity and time-to-interactive. Compare size and quality on target hardware. |
| Automated playtesting | Run an agent-driven or deterministic scenario with genuine inputs through representative game loops; capture screenshots, logs, camera and trace evidence. Use navigation or behavior test fixtures only where applicable. | Detect blocked paths, clipping, input failures, stalls and regressions; repeat the same route after corrections and verify the actual playable build. Preserve the user's saves. |

## Suggested evidence record

- Build / exact commit, renderer and target hardware
- Intended visual target / gameplay scene, camera, resolution, settings and input route
- Before / after screenshots or recordings, CPU/GPU and frame-time metrics, peak memory, loading/delivery size as applicable
- Changes and asset provenance/reusable metadata
- Real gameplay interaction tested; risks, unverified conditions and any rollback/next action
- Human judgment requested only for creative preference or experiential qualities an agent cannot establish from the evidence

## Examples

- **Stylized low-end 3D:** If everything reads as gray boxes, compare the actual playable camera to an approved art reference. Start with a cohesive material palette, silhouettes and directional lighting; verify representative dense gameplay and frame pacing before adding more shading or geometry.
- **Action game:** Apparent sliding on stairs can be a root motion, controller or IK issue. Match the route, inspect foot contacts and animation blend state, fix the identified layer, and compare before/after motion and performance.
- **Browser delivery:** Establish target browsers and device class, measure actual load/scene duration and package size, then select engine-supported mesh/texture formats, compression and streaming. Verify decode and render results and a supported fallback.
- **Procedural environment:** Keep a seed and parameters editable, verify asset import and collision at multiple generated variants, and confirm authored boundaries survive the production path.

Source inspiration: [@TokenGremlin, X post](https://x.com/TokenGremlin/status/2138359839491580193), provided by Joshua McVay on December 30, 2026. Claims from the post are treated as examples requiring local verification. The written lens framework and evidence record are original synthesis.
