---
name: game-3d-visual-craft
description: Design, audit and improve believable or stylized 3D game visuals through material response, environmental detail, lighting, atmosphere, scale, composition and carefully budgeted visual effects. Use for flat-looking scenes, repetitive terrain, plastic surfaces, weak environmental depth, character eyes, water, weathering, visible contact and renderer-aware polish.
---
# Game 3D Visual Craft

Make the world feel coherent, tangible and intentionally art-directed within the project's actual visual style, gameplay rules and hardware budget. Use realistic perceptual cues when they strengthen the intended experience; do not force photorealism onto stylized games. Review-only unless implementation is authorized.

## Establish the scene

- Identify exact build, engine/rendering path, target hardware and resolution, camera behavior, intended palette, world scale, time/weather and scene purpose. Inspect actual game rendering from expected player viewpoints, including moving and busy scenes.
- Capture comparable baseline views and frame-time/memory measurements where available. Identify the first concrete visual problem (e.g. floating props, tiled terrain, dead eyes, flat water or illegible silhouettes). Do not infer quality from source files alone.
- Read [visual-techniques.md](references/visual-techniques.md) for relevant techniques, implementation tradeoffs and lower-cost fallback options. Prefer a coherent art-direction fix over stacking unrelated effects.

- For stylized 3D, retrieve a targeted [lighting and shader recipe](references/stylized-shader-recipes.md) by symptom (plastic shading, floating props, grass, outlines, water foam, flat magic glow, unreadable values or empty air).

- For canopy normals, rooted grass, shared wind, actor bending, vegetation translucency and LOD or particles, use [foliage-wind-recipes.md](references/foliage-wind-recipes.md).

- For a focused hybrid lighting, dynamic reflection, exposure continuity or film-shot problem, use the cinematic-lighting skill when available.

## Apply a layered approach

1. Start with geometry scale, silhouettes, credible normal direction, small intentional edge treatment and contact. Preserve required dimensions, interactive geometry, collision and navigation.
2. Calibrate materials using plausible color, roughness, metallic/dielectric response, environment maps, wear masks, thickness, emission and depth. Let actual environment and state influence appearance, not arbitrary repeated noise. Separate optical effects from authoritative gameplay state.
3. Establish motivated lighting and environmental depth: key light, sky/fill, shadow softness, exposure, atmospheric perspective and contact shading. Add light shafts, reflection, localized transmission and bloom only where motivated; bloom is not actual nearby illumination.
4. Add contextual detail and variation: habitat-appropriate clustered scatter, layered texture scales, contact-dependent traces, coherent window/interior proxies, and scale reference objects. Keep procedural seeds stable across chunk boundaries and unaffected gameplay.
5. Shape attention with composition, temperature contrast and depth; reserve strong blur and focus changes for suitable moments. Protect threats, route readability, HUD and visual accessibility. Respect existing motion preferences and avoid unnecessary flicker.

## Budget and prove

- Reuse the existing toolchain and material/asset pipeline. Choose techniques appropriate to supported renderer; use baked/manual or shader-based approximations where expensive real-time features are unsupported. No new engines, hardware demands or third-party installations without authorization.
- Use bounded instance density, LOD, texture memory, material batches, particle counts and effect ranges. Avoid repeated unique materials, excessive transparent overdraw or unbounded track accumulation. Compare representative performance including tail latency.
- When authorized, implement changes in the actual game and verify against matched before/after captures at real player camera ranges and moving viewpoints. Include relevant visual state transitions, object/character contacts and performance checks. Confirm purely visual changes preserve gameplay and persistence. Separate cinematic rendering from active play.
- Record concrete evidence and remaining uncertainties, including support across selected renderer tiers. Do not assert subjective acceptance on the user's behalf.

## Deliver

Provide prioritized observed visual problem, player impact, applicable technique, art-direction choice, editable implementation or proposed change, visual/performance evidence and remaining risk. Use game-production-quality for broader asset, audio and production audit; game-combat-feel for action feedback; game-release-readiness for cross-lifecycle validation.

Credit: original workflow synthesis inspired by [@cryptowluha's visual-technique series](https://x.com/cryptowluha/status/2138267182588911958). Third-party images and wording retain their respective rights.
