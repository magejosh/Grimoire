---
name: game-combat-feel
description: Design, audit or tune combat feedback, attack timing, contact readability, responsive controls, defensive cues and impact in action or turn-based games. Use for weak-feeling attacks, confusing hits, unreadable enemy intent, input latency and combat polish.
---
# Game Combat Feel

Make each combat exchange readable, responsive and consequential within the game's existing rules, style and performance budget. Use the specific combat techniques that solve the observed problem. Review-only unless implementation is authorized.

## Establish the contract

- Identify the exact playable build, genre, perspective, action rules, target hardware, combat clock, camera, expected input latency and intended feel. Capture one representative encounter at ordinary and peak load. If there is no playable build, label design proposals and predicted outcomes.
- Trace a representative action from input or AI intent to preparation, authoritative resolution, feedback, recovery and next legal action. Compare a hit, a miss, defended/resisted attack, decisive result, and interruption where supported.
- Separate actual rule outcomes from visual and audio presentation. Preserve damage, costs, hit reach, stun/displacement, timing, action count and saves unless the requested design permits changes. Use real elapsed time or a defined simulation tick, not variable render frames, for authoritative windows.

## Choose techniques

Read [combat-techniques.md](references/combat-techniques.md) to select the relevant techniques and tests. Start where player understanding or control breaks first. Prioritize contact truth, readable cues, legal actions and clear graded feedback; excessive spectacle may conceal these signals.

- For real-time combat, tune preparation/active/recovery windows, buffers and permitted cancels; distinguish collision and interruption rules from cosmetics.
- For turn-based combat, preserve the turn model. Use deliberate anticipation, contact feedback, clear action resolution and earned payoff; use real-time windows only if the rules actually provide them.
- For large crowds, cap or aggregate local effects, audio voices and camera impulses; preserve visibility of high-priority threats and important player actions. Do not stall the simulation because many agents landed hits.
- Keep effect intensity controllable, avoid rapid/high-contrast repeated flashes, and convey required outcome information using additional non-color/non-audio cues. Keep reduced-motion and reduced-effects versions clear.

- If hits lack weight, [KyLove's impact reference (card 08)](https://x.com/Kong_Hank/status/2138581990542868943/photo/8) illustrates a contact-local brief flash and direction-aligned streaks. Treat its suggested 40–60 ms pause as a presentation-only tuning candidate, never an automatic simulation freeze. Avoid flash repetition and camera disruption; keep readable alternatives.

## Deliver and verify

1. Produce a concrete baseline: exact scenario, inputs, action timeline, resolved outcome, rendered footage or screenshots when useful, frame-time distribution, audio evidence as applicable.
2. Diagnose the earliest weak/confusing moment and propose the relevant technique(s). Describe affected rules, effect parameters and expected player-facing result. Retain existing art direction and use the current engine and tools.
3. If authorized, implement in the project and run matched before/after evidence on the same encounter, including the relevant edge cases in the technique reference. Test collision, timing, input and state transitions when those rules change; verify cosmetic changes cannot affect simulation.
4. Report observed improvement, remaining risk and evidence limits. Ask the player for subjective readability/feel decisions only; agents own mechanics, build/load and technical verification.

Deliver a compact table: **observed problem | combat evidence | technique and parameter | result/next test | remaining risk**. Avoid arbitrary universal timings, adding unsupported mechanics, or changing balance to simulate polish. Use game-design-principles/evaluation for broader rules design, game-audit-fun-factor for weak gameplay loops, and game-production-quality for broad audiovisual and performance production.

Inspired by [Combat Design Field Notes shared by @Jessica74087045](https://x.com/Jessica74087045/status/2138085409858994182). Original workflow synthesis by Mageworks Studio; third-party source images and wording remain their respective property.
