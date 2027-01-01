---
name: cinematic-lighting
description: Design or diagnose cinematic lighting and reflections in interactive 3D worlds, virtual production sets and rendered film shots. Use for flat interiors, lightmap and dynamic light decisions, moving reflections, wet surfaces, exposure or door and lighting flicker.
---
# Cinematic Lighting

Build a coherent light transport and shot-continuity plan for the actual renderer. Keep the existing engine and intentional look. Do not force photorealism onto a stylized project. Review-only unless implementation is authorized.

## Decide what moves

Identify the target scene, camera paths, actual renderer, target device, runtime or offline render, day/night, destruction, dynamic actors, weather, and desired look. Establish which geometry, lights, and material properties remain stable. Record the resolution, exposure/tone mapping and baseline frame times (game) or render cost (film).

- Static surroundings and fixed illumination: evaluate baked diffuse indirect light and probes. Keep direct, indirect and specular contributions distinguishable during diagnosis.
- Changing sun, destructible surfaces or evolving weather: prefer supported dynamic or authored approximations. If caching, version by relevant geometry, material and light inputs; invalidate affected regions and provide an acceptable fallback while updating. Never leave visibly stale cached light on changed geometry.
- Moving props and lights: budget dynamic shadows and local indirect approximation separately. A mirror, puddle and rough wall do not require the same reflection strategy. Only spend on dynamic reflected views when the shot or interaction warrants them.
- Choose by measured quality/cost on the existing supported renderer, not a device-agnostic promise. Compatibility and mobile paths may need authored light/shadow textures or simpler probes; don't assume a high-end GI implementation is available.

## Retrieve the relevant recipe

| Symptom | Diagnose and apply | Verify |
| --- | --- | --- |
| Dead/flat shaded surfaces | Isolate direct, ambient and bounced components. Give shadowed surfaces plausible environmental color and direction rather than brightening all shadows. | Fixed camera/exposure: indirect-only toggle changes shadow detail without moving direct highlights. |
| Reflections appear painted on or wet/dry surfaces look identical | Separate albedo, roughness, normal and reflection; avoid prepainted highlights in source textures. Prefer spatial probes for broad surfaces; consider mirrored view for pivotal planar water. | Lateral camera motion shifts highlights and reflected geometry; rough/grout/chipped areas respond distinctly. |
| Light flickers at a doorway or under the floor | Inspect coincident geometry and depth ordering before altering lights. Check portal visibility for main AND reflection cameras, shading bounds, shadow cascades and exposure. | Replay short crossing in each direction and near-identical camera positions; lock exposure and disable grain/motion blur during comparison. |
| Colored glass or projection seems disconnected | Share one design mask between visible glass, transmitted color and projected/baked light; respect physical geometry or clearly art-direct the projection. | Compare the glass design, floor projection and reflection from planned angles. |
| Detail disappears or frame rate collapses | Cluster plausible detail, batch repeated instances, cull concealed or subpixel fragments; budget shadow casters and expensive reflections separately. | Same camera route at near/far ranges; measure first-load costs, p95 frame time and memory. |

## Film versus interactive delivery

For cinematic sets, separate a preview-quality lighting path and an approved final shot render. Use fixed light caches where the lighting and set remain static; invalidate by shot/continuity group when relevant inputs change. Check moving characters and effects under the chosen lighting. Use high-quality motion blur, sampling, denoising and HDR only when supported by the delivery or art direction. Keep output color/transfer function explicit. Verify the actual moving sequence, temporal stability, exposure continuity, and render time rather than a single impressive still.

For games, measure on target hardware and verify across interaction paths, time/weather transitions, save/reload and player-camera motion where relevant. Keep physics, simulation and authoring source independent from the lighting representation.

Deliver a reproducible diagnosis, selected techniques, editable implementation or actionable plan, matched visual evidence and measured cost; identify untested platforms and remaining subjective art decisions.

Inspired by [Thomas Ricouard's Afterlight case study](https://developers.openai.com/blog/building-afterlight-with-astra). Original agent workflow synthesis by Mageworks Studio; source is an example, not a benchmark to reproduce.
