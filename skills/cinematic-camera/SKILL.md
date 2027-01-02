---
name: cinematic-camera
description: Plan, compose, direct, and evaluate cinematic camera shots for games, virtual production, animation, generated video, and live-action film. Use for shot lists, camera angle and lens choice, framing, scale, foreground depth, blocking, camera moves, shot continuity, or diagnosing flat and unclear composition. Apply cinematic-lighting separately when the problem is illumination or reflections.
---
# Cinematic Camera

Choose the shot by what the audience needs to perceive or feel at that particular beat. Preserve the project's visual style, character identity, world geometry, and intended continuity. Use the actual production workflow and distinguish an editable camera rig from a prompt for an image/video model. Planning and review only unless implementation is authorized.

## Establish the shot

- Identify the story beat, focal subject, eye line, relevant action, audience viewpoint, intended feeling, aspect ratio, delivery frame rate, and adjacent shots.
- Inspect an existing frame or rough blocking where available. Determine whether the issue is perspective, composition, relative scale, depth, focus, camera movement, or illumination. Avoid changing multiple unrelated variables to fix one issue.
- Decide what must remain visible, what can be obscured or cropped, and what should guide attention. For gameplay, preserve input, hazard/target readability, UI and player control; stage dramatic cameras in authorized moments.
- Match camera distance and height, aim/roll, focal length or FOV, sensor/gate and focus to the actual scene. Camera position changes perspective. Focal length alone changes framing rather than relative perspective. Convert full-frame-equivalent examples to the actual renderer's gate and aspect ratio.

## Select a recipe

Use [camera recipes](references/camera-recipes.md) for twenty targeted techniques. Pick one primary composition and a supporting technique if needed; do not layer every effect onto one shot.

| Desired result | Candidate recipes |
| --- | --- |
| Make an object or location feel immense | 01 compressed perspective, 02 low angle, 03 overscale crop, 05 vertical convergence |
| Direct attention toward a character, reveal or destination | 04 leading lines, 07 nested frame, 09 over-the-shoulder, 15 foreground layer |
| Emphasize mood, vulnerability or power | 08 silhouette, 10 sky-dominant, 14 rolled horizon, 17 high-angle power contrast |
| Clarify action, objects or spatial relations | 11 wide-angle proximity, 12 top-down, 13 lead room, 16 axial symmetry |
| Create intimacy, solitude or a deliberate composition | 06 reflection, 18 extreme close-up, 19 off-center framing, 20 distant subject |

These are choices, not universal rules. Establish geography before an extreme close-up when necessary; preserve readable silhouettes and eye lines. Avoid camera distortion of identity or object scale unless the shot calls for it.

## Build a shot brief

For each shot, specify:

- Shot ID, story event, start/end frame or duration, focal subject and desired viewer attention.
- Camera placement relative to world anchors, height, orientation, roll, lens/FOV and gate, focus target/range, depth of field and framing boundaries.
- Character and prop blocking; relevant foreground, midground and background; intended screen direction and eyelines.
- If moving: start/end transforms, path, aim target, duration, velocity/easing, motion blur and any collision or occlusion constraint.
- Lighting continuity, exposure and color reference. Pair with cinematic-lighting if illumination needs redesign.
- Acceptance: one visible outcome tied to the beat and specific elements that must stay unchanged.

For generative video, turn the brief into a concise prompt with a stable scene and reference identity, one camera instruction, subject action, timing, framing and negative constraints on unintended cuts, morphing, shifts of camera or camera/object motion. Do not assume a model obeys physical lens values. Check results. For code-rendered scenes, store actual camera parameters in an editable shot record; evaluate by fixed time/frame, preserving the existing source and assets.

## Verify the sequence

1. Compare matched reference and proposed frames from the same scene, with intended framing changes only. Inspect readable focal point, scale cues, foreground occlusion, edge crops, line direction, eye line, depth and focus.
2. For motion, render an inexpensive preview with start, midpoint, end and high-risk frames. Check actual interpolation, horizon, speed, camera collision, near-plane clipping, subject drift, focus changes, temporal continuity and cut direction. Keep timing aligned with action and sound.
3. In edited scenes, inspect adjacent shots for identity, screen direction, match-on-action, eyeline, geographic clarity and lighting continuity. Break continuity deliberately for the story, not as an accident.
4. For live game cameras, test player control handoff, cancellation, restoration, combat/navigation visibility and camera collision under relevant paths; respect motion-sensitive settings and target frame budget. For rendered film, check full-speed playback, final crop and export rather than judging stills alone.
5. Deliver the selected shot list or changes, the actual camera setup or prompts, matched frames/preview if authorized, and observed technical checks. Label artistic judgments as such and identify untested cases. Preserve editable sources and let the creator judge the intended feel.

## Adjacent skills

- cinematic-lighting: light transport, exposure, reflections, continuity and cost.
- game-3d-visual-craft: material response and environmental detail.
- spatial-sound-design: sound perspective, motion/time cues and scripted events.
- game-emotional-feel: emotional goal of gameplay interactions.

## Source

Inspired by [@0xclayo's illustrated camera composition reference](https://x.com/0xclayo/status/2139119777423708246). Original Mageworks Studio workflow synthesis and recipe descriptions; source images and exact prompts are not bundled or relicensed.