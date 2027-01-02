---
name: game-boss-encounter-design
description: Design, revise or audit boss fights and major encounters through readable threats, phase progression, punish opportunities, arena positioning, resource tradeoffs, teaching and retry loops. Use for encounter structure and fair boss mechanics; use game-combat-feel for contact feedback and control responsiveness alone.
---
# Game Boss Encounter Design

Create a memorable, readable encounter whose challenge comes from meaningful decisions and execution, not merely a larger health pool. Fit the actual game's rules, genre, progression, camera, difficulty and hardware. Review or propose changes unless implementation is authorized.

## Establish the contract

- Identify boss fantasy, intended challenge, combat clock, player verbs/defenses, positioning, resource constraints, accessibility, intended encounter and retry duration. Inspect an actual playable encounter if available; distinguish observed findings from design proposals.
- Map the learning arc: what players already know, what this fight teaches, where they practice safely, how later phases combine familiar abilities, and the payoff. In turn-based combat use existing legal decisions, turn order and explicitly signaled consequences instead of twitch-response windows.
- Identify the authorities for attacks, state changes, damage, resources, spawning, collision, saves and retries. Preserve accepted rules unless the requested design explicitly changes them; separate presentation and authoritative mechanics.

## Author or diagnose

Read [encounter-patterns.md](references/encounter-patterns.md) and select patterns that address the actual defect or intended encounter. Use numeric examples only as tuning baselines.

For each tactic, define its trigger and eligibility, range, readable warning, legitimate player responses, resolved effect, recovery/counter opportunity, follow-up and interruption. Define phase thresholds and one-time transition rules; taught variations and safe alternatives; the arena's affordances, dominant threat/add pacing, resource costs, visible progress and permitted recovery after mistakes.

A delay, feint, hazard or resource tax should be legible with credible counterplay, not a surprise penalty for a successful response. Use Game Combat Feel for detailed contact, timing, input and impact work and Game Design Principles for broader progression and choice systems when available.

## Verify

- Compare representative ordinary and peak-load encounters with matched state and inputs. Log cue timing, player choices, active resolution, effects, recovery and phase changes. Vary legitimate tactics, range and resource availability.
- Check threshold crossings during attacks, repeated triggers, interrupt, overlapping threats, zone transitions, valid attack windows and bounded damage/reward/cancel rules. Confirm no unintended damage or double application; no infinite stun/cancel loops or unavoidable surprise.
- Test death/retry and save/reopen where supported. Restore intended encounter state and maintain persistent consequences according to the game's design; record actual retry time and ensure no duplicated rewards.
- Report observed evidence, the concrete issue and targeted test. Label proposed changes when no build exists. Leave challenge, satisfaction and memorable payoff to human playtest judgment.
