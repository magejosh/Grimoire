---
name: game-production-quality
description: Audit or improve a playable game's visual quality, asset pipeline, animation, physics, audio and runtime performance using matched evidence from its target hardware. Use for art-direction and technical-polish reviews, asset optimization, playable quality passes and authorized production improvements.
---
# Game Production Quality

Help the game look, sound and feel intentional on its target hardware. Work with its existing engine, pipeline, art direction, gameplay and available tools. Review-only unless implementation is authorized.

## Establish a baseline

1. Identify the exact build, representative playable scene, intended art direction and target devices. Inspect actual rendered gameplay, not just a staged screenshot. Note the renderer, resolution, camera, gameplay state, quality settings, assets and hardware. If you lack a playable build, identify which conclusions are predictions.
2. Capture a matched baseline: comparable camera/path and state; representative movement, interactions and asset density; relevant CPU/GPU frame-time distribution (include the slow tail), memory, loading and delivery size. Establish audio and visual evidence as appropriate. Use the platform's profiler; avoid masking stalls by relying on an averaged FPS or a single still.
3. Select the production lenses in [production-lenses.md](references/production-lenses.md) that address observed weaknesses. Respect stylization, 2D/3D requirements, hardware, budgets and deliberate simplicity. Make missing evidence explicit. Set measurable budgets from the project/device; make recommendations proportionate to player impact and practical cost.

For focused acoustic or state-responsive audio problems, use spatial-sound-design when available; for complex baked/dynamic lighting tradeoffs, use cinematic-lighting.

## Plan and deliver

- Choose the smallest cohesive fix that addresses each diagnosed quality problem while preserving all agreed outcomes. Explain why the issue matters in the actual game, what changes, and how it will be proven. Existing working tools and assets come first.
- Establish asset conventions before generating or importing: source/provenance, scale, orientation, pivot, naming, material/color space, collider, rig/attachments, LOD, triangle/texture budgets and export targets where applicable. Keep editable authoring data and game-ready output separate and reproducible. Reuse existing installed tools; obtain approval for new services, paid generation or otherwise consequential actions.
- For several independent production tasks, use specialists when authorized and practical; one integrator owns the scene, asset manifests, import settings and end-to-end verification. Define interfaces and quality gates before independent work. Keep original assets and avoid duplicate pipelines.
- When authorized, implement the fixes in the project, then compare the same playable camera/route, workload and controls with the baseline. Test meaningful risk cases such as navigation after geometry changes, animation foot contact, audio occlusion, streaming seams or save/load as applicable. Verify the source, import and runtime result together. Preserve previous working state and report any regression.
- Report visual qualities with concrete evidence (silhouette, composition, color, readable surface response, motion), actual performance and test scope separately. A still cannot prove animation or FPS. Report unavailable or untested evidence honestly; do not claim aesthetic acceptance on the user's behalf.

## Result

Deliver an evidence-linked, prioritized table: **observed issue | player impact | proposed or implemented change | quality/performance evidence | remaining risk**. Include exact build and test conditions, a compact before/after comparison where available, and clearly distinguish observed, inferred and untested results. Finish with the actual ready-to-use gameplay improvement or, for review-only work, a concrete plan. Ask the human for art direction and subjective feel only where their judgment matters.

For gameplay-loop fun, use game-audit-fun-factor; for mechanic design or principle adherence, use game-design-principles or game-design-evaluation.

Inspired by [@TokenGremlin's game development tips](https://x.com/TokenGremlin/status/2138359839491580193). Original workflow synthesis by Mageworks Studio; third-party claims, assets and instructions retain their own rights.
