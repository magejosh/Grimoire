---
name: game-release-readiness
description: Plan and audit evidence-based game development and release checks across design, marketing, planning, technical robustness, playtesting, communication, scope dependencies and tools. Use for pre-release readiness, milestone risk, QA plans, regressions, player onboarding, marketing promise and production workflow evaluation.
---
# Game Release Readiness

Establish whether the intended experience is ready for its current milestone or release, using reproducible player-facing and technical evidence. Apply during development, not just at publication. Preserve the complete approved game and its ambitions. Review-only unless edits are authorized; publication requires its own authorization.

## Establish context

- Identify intended player/genre, complete agreed scope, milestone/release target, exact build and configuration, supported hardware and controls, target performance, known limitations and relevant saves/seeds. Read actual project requirements and prior decisions.
- Select applicable tests from [readiness evidence catalog](references/readiness-catalog.md). Include every applicable area in a comprehensive readiness audit; for targeted changes select only the affected paths, dependencies and concrete risks. State exclusions and why. Use one build/test pass for related work where feasible.
- Set measurable acceptance criteria before testing, based on the game's actual contract. Use representative scenarios and the hardest credible case, not only a convenient smoke test. Keep test data isolated; never overwrite the player's real saves, disable services globally, or remove required plugins from the active project.

## Collect and judge evidence

1. Design: examine choices after mastery, comprehensible failures, counterplay, rewards, voluntary engagement, consumable incentives, route tradeoffs and economy.
2. Marketing: test the player-facing promise with actual gameplay, visual comprehension, identity and the path from promotion to playable build. No publication or outreach unless separately authorized.
3. Planning and scope: validate risky assumptions first; map dependencies, complete functional paths, combination costs and content reuse. Estimate all necessary work and preserve the approved design. A prototype is an experiment; a milestone is a checkpoint. Do not cut features or redefine success without approval.
4. Technical and testing: test exact state transitions, invariants, save migration, transaction idempotence under interruption, deterministic reproduction, input handoff, collision and target-hardware performance. Compare known-bad and fixed behavior with matched inputs when useful. Keep unsupported cases clearly labeled.
5. Communication and tooling: preserve player observations, reproducible conditions and decisions; show what blocked actions require. Measure actual edit-to-play and release bottlenecks, check dependency versions, and ensure recurring exports are repeatable.

Agent tests may confirm observable game state or artifacts. Real player observations are required for audience recall, subjective enjoyment and uncoached comprehension. Do not fabricate participants, observations, surveys or metrics. Avoid asking the owner to redo technical checks already verified; request only specific subjective judgments or unavailable required human evidence.

## Prioritize and resolve

Report evidence-backed blockers, major issues and actionable polish in priority order. Separate observed defects, design tradeoffs, hypotheses and unavailable evidence. If authorized to fix, implement the smallest necessary change that preserves all agreed requirements, then repeat the affected cases; retain baseline and post-fix evidence. Reuse installed tools and the project's existing pipeline. Never imply that a green smoke test proves subjective quality, broad compatibility or total readiness.

## Deliver

Record build, scope, tests/criteria, results with evidence, status (pass, fail, untested, blocked, not applicable), confidence, remaining risks and next action. Report actual coverage; a relevant untested release-critical risk prevents a confident readiness claim. Avoid invented universal scoring cutoffs. Use sibling skills for deeper work: game-design-principles (design), game-design-evaluation (evaluation), game-audit-fun-factor (engagement), game-production-quality (polish), game-combat-feel (action feedback).

Credit: original synthesis inspired by David Norman's [game development checks](https://davidnorman.dev/game-checks/). The author's images and text are not redistributed with this skill.
