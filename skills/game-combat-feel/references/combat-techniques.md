# Combat techniques: selection and verification

Use the entries that fit the game's actual combat and desired style. Numbers identify the inspiration collection, not required features or a fixed sequence. Time examples are tuning baselines; specify milliseconds or fixed ticks and record the reference rate. A 60 Hz simulation tick is 16.67 ms; a 3-tick pause is 50 ms.

## Action timeline and control

| Technique | Implement or evaluate | Failure to test |
|---|---|---|
| 02 Anticipation | Different preparation poses/curves and cue lengths communicate attack intent, speed and force. Accept immediately where rules permit; player action responsiveness and enemy warning duration need separate tuning. | Lightweight moves feel sluggish; threat cue too short or identical for differing timing. |
| 03 Follow-through | Continue natural motion beyond contact, settle in recovery, permit legal action at the designed transition. | Snap to idle, unnaturally long recovery, input permitted too early/late. |
| 12 Active frames | Mark startup, active and recovery intervals explicitly. Example 7/4/9 ticks at 60 Hz ≈ 117/67/150 ms. Resolve only during the intended interval, maintain per-attack/target bookkeeping, arbitrate simultaneous events. | Repeat damage from polling collisions, hit during startup/recovery, wrong order at boundary, missed collision during frame hitch. |
| 13 Input buffer | Record a recent press with lifetime and intent; consume once when allowed. Example 70 ms early. Expire or clear on interruptions, death, scene changes and other invalidating transitions. Choose whether lifetime uses real or simulation time during hitstop. | Stale/duplicate attacks, buffered command after stun/death, held input treated as repeated press without design permission, wrong cancel. |
| 15 Cancel windows | Explicit action-to-action transition rules with start/end, resource costs and hit/miss/block conditions where needed. Preserve commitment outside the window. | Unlimited cancels erase risk, duplicate resource spend, skip recovery/cooldown, animation/rule mismatch. |
| 17 Combo escalation | Identify opener, follow-up and finisher; raise motion, reaction and emphasis proportionately while keeping early hits satisfying. Reset on expiry or interruption. | Infinite chain, wrong reset on miss, first strike feels empty, overblown finisher. |

## Impact vocabulary and audio

| Technique | Implement or evaluate | Failure to test |
|---|---|---|
| 01 Hitstop | Begin only on a resolved contact. Example 2–5 fixed ticks (~33–83 ms at 60 Hz); grade by event importance. Prefer actor-local or presentation-local pause in large battles, with explicit handling of input, physics, sound and UI clocks. | Every collision freezes unrelated agents, repeated hits stack unbounded pauses, timers/damage duplicate or input is lost. |
| 04 Impact flash | Short localized surface response only for the intended resolved event; example 1–3 fixed ticks. Restore base palette, cap repeated effects and provide reduced flash alternatives. Use different defense feedback. | High-contrast repeated/fullscreen flashes, indefinitely resetting effects, flash on miss, color-only confirmation. |
| 05 Squash and stretch | Animate the visual model along impact direction with compensating perpendicular deformation; ease back. Keep authoritative collision and aiming anchor unchanged for cosmetic effects. | Distorted collision/hurtbox, deformed aim, stacking scale or not restoring on interrupt. |
| 06 Screen shake | Brief damped impulse, e.g. 100 ms for a strong hit. Cap or blend overlapping impulses and tune accessibility control with targets still readable. | Every hit shakes continuously, obscured threats, aim drift, HUD movement harms reading. |
| 07 Directional kick | Map contact direction into a small presentation-space camera offset; decay without overshoot; avoid modifying aiming or collision. | Losing target framing, drift after repeated/offscreen impact, direction mismatches camera perspective. |
| 08 Hit sparks | Emit brief directional material/context-specific particles at the resolved contact point; budget density by importance; pool/reuse when appropriate. | Effects at target center rather than actual contact, invisible obstruction, excessive cost in crowds. |
| 11 Attack trails | Sample recent visual weapon positions, fade tail, align visible arc with actual reach and attack interval. Disable on state interruption. | Visible area implies unreachable damage or persists after cancellation, excessive alpha fill. |
| 16 Layered hit audio | Separate motion/anticipation cue, actual contact transient and optional low/mat-specific accent. Differentiate block/miss/resistance; cap or prioritize voices and peak levels in crowds. | Contact audio on missed attacks, same cue for all outcomes, clipping/bass buildup, audio delay masks contact. |
| 20 Finisher slow motion | Trigger on a confirmed decisive event only. Keep interaction rules understandable, use bounded deceleration and return with restore on interrupt/scene transition. Avoid global slow if incompatible with active simultaneous combat. | Stuck time scale, every enemy death slows the game, repeat trigger, desync or missed input. |

## Honest contact, reactions and defenses

| Technique | Implement or evaluate | Failure to test |
|---|---|---|
| 09 Knockback | When the rules permit, apply target/attack-specific displacement with obstruction, occupancy, elevation and navigation handling. Treat gameplay displacement separately from cosmetic recoil. | Wall clipping, pushing outside legal area or combo reach, collision against allies, incorrect resistant targets. |
| 10 Hitstun and stagger | Express stagger through visible recoil. If mechanical interruption is intended, define duration, immune states, priority, recovery and resistance. | Unbounded stunlock, false interruption on resisted attacks, failure to resume AI/intent. |
| 14 Forgiving hitboxes | Separate attack volume, vulnerability volume and locomotion collision. Match visible arc/position; consider small predictable tolerances only when intended. | Invisible reach, unexplained misses, through walls, inconsistent result across angles/low FPS, altered balance under cosmetic changes. |
| 18 Enemy telegraphs | Distinguishable warning pose, sound, shape or other cue, difficulty-specific reaction time and consistent opportunity after commitment. Apply redundancy to cues as needed. | Same cue for substantially differing outcomes, unreadable crowded warning, surprise damage with no fair response. |
| 19 Perfect parry | If the rules support timing, evaluate at actual authoritative contact; distinct ordinary/perfect/failed outcome, feedback and bounded counter opportunity. In turn-based games express explicit legal reactions and rules rather than requiring twitch timing. | Perfect window effectively ordinary block, exploits against multi-hit, duplicate counter, mismatched cue/contact. |

## Baseline and matched evidence

Use representative real gameplay at target resolution and hardware, comparable encounter state/route/inputs. Record time from acknowledged input to action and outcome; if feasible show timeline markers for wind-up, active, recovery and permitted transition. Resolve hits in the simulation and record feedback delivery separately. Compare low, normal and high frame-rate conditions or known hitch cases when timing code changes, plus ordinary and peak crowd density. Measure frame-time distribution and audio concurrency when effects are added; do not equate a still with readable motion or a successful compile with responsive input.

Choose applicable scenarios: hit/miss, ordinary vs strong, block/resist, near reach boundary, wall/obstacle, interrupted move, death, simultaneous attacks, repeat loops, reduced effects, scene transition and state restoration. Preserve rule assertions and project-specific accepted behavior. Only rerun unaffected tests if a shared system actually changed.

A designer should be able to choose intensity and see or hear the effect. Subjective checks focus on distinguishable outcomes, readable enemy intent, responsiveness, sustained legibility and satisfying payoff. Document measured vs predicted improvements and the narrowest outstanding uncertainty.
