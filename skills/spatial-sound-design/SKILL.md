---
name: spatial-sound-design
description: Design, generate, layer, implement or diagnose responsive spatial sound for games and cinematic scenes. Use for dry source effects, ambient zones, occlusion, reverb, Foley, event-driven cues, underwater and motion transitions, or sound mixes that mask important action.
---
# Spatial Sound Design

Create an audible world that responds to actual events and perspective. Preserve existing audio tools and project conventions. Review-only unless implementation or generation is authorized.

## Sound plan

Establish intended perspective and emotional progression, the source/emitter locations, acoustic zones, gameplay or shot events, and delivery format. Identify existing audio buses, assets and supported spatial features. Distinguish ambience, dialogue, Foley, effects, and original score; make each independently adjustable. For a game, set voice, latency, memory and CPU budgets from the target platform. For film, plan stems and a cue sheet against the actual picture.

## Retrieve a matching recipe

| Symptom | Apply | Verify |
| --- | --- | --- |
| Source feels camera-locked or rooms feel empty | Use dry local emitters, distance attenuation, panning/occlusion, region-dependent reverb plus separate ambient beds. Prefer native engine primitives before custom HRTF or acoustic simulation. | Walk past and turn away; distinguish source direction and doorway/room changes with headphones and speakers. |
| Motor or machinery feels disconnected | Give independently driven moving parts separate steady loops; map pitch/gain to actual speed/load with bounded smoothing. | Change load and stop/restart; no inappropriate pitch jumps, clipping or loop seam. |
| Footsteps, swimming or hits fire incorrectly | Schedule one-shots from validated movement/foot contact, animation event, collision or actual gameplay transition, not held input alone. Use cooldown or unique event identity as appropriate. | Walk into a wall, interrupt movement, repeat or restore state; no phantom or duplicate cue. |
| Environmental boundary pops or flickers | Crossfade independently controlled above/below/inside/outer beds, with a small transition band and hysteresis. Trigger entry/exit Foley separately; adjust filters and wet/dry sends. | Traverse both ways and oscillate at the boundary; no clicks, masking or repeated splash cue. |
| Impact is buried by ambience/music | Separate critical cue bus; automate or duck competing layers before/on the event and smoothly recover. Use intentional quiet judiciously. | Listen through the normal and loudest representative encounter; cues remain distinct without harsh gain jumps. |
| Scene emotional timing feels wrong | Break breath, weather, action sound and score into independently timed assets. Align cue envelopes with the observable action, not an arbitrary duration. | Replay the actual sequence and adjust phrasing, reaction delay and recovery to match motion. |

## Generate usable source assets

Give each requested sound an independent prompt: physical source and material, action/load, sound envelope, perspective/microphone distance, duration, steady loop or one-shot, isolation constraints, and useful variants. For spatial emitters, prefer dry isolated recordings with appropriate mono conversion if needed; stereo beds may suit broad ambience. Do not bake a space into the source if acoustics need to change at runtime.

Generate original audio using the available authorized sound workflow (Sound by default); preserve your existing production method. Listen to each take, identify a concrete deficiency, revise the prompt, and compare a new take. Trim to intentional start/end, shape loop joins without destroying transients, validate loudness/peaks, and preserve the original. Keep separate stems, names and provenance. Do not reconstruct protected music or fetch protected recordings.

## Prove delivery

Games: use event-driven emitter pooling and per-bus controls, with bounded concurrent voices, distance culling, appropriate compression/streaming and supported engine spatialization. Measure the crowded scene on target hardware; validate occlusion and timing with the actual rendered game. Never infer performance from the number of audio assets.

Film: keep dialogue, ambience, Foley, effects and original music separate in the edit; automate perspective and reverb across cuts, protect intelligibility, and sync events to actual picture. Export editable stems, cue sheet and final mix according to delivery specs. Listen to the rendered cut, checking peaks, transitions, spatial placement and sync.

Deliver an asset/cue plan or verified edited result, with relevant source generation settings, mix or runtime controls, measured limitations and reproducible listening checks.

Inspired by [Axel Delafosse's 3D sound case studies](https://developers.openai.com/blog/how-to-make-your-3d-worlds-sound-better). Original agent workflow synthesis by Mageworks Studio; examples do not establish universal runtime performance.
