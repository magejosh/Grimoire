# Game Design Evaluation Matrix

Version 1.0. Inspired by @gognaa's *Game Mechanics That Make Games Fun* (20 numbered principles), [source](https://x.com/gognaa/status/2137959034422776174). This original rubric adapts the principles across genres; the source's numerical examples are tuning hypotheses, not universal requirements.

## Scoring protocol
Before reviewing, record game version, platform, genre, player audience, intended experience, scope, accessible evidence and predetermined applicability. Weight 2 = central to intended experience; 1 = relevant; NA = genuinely irrelevant to the genre/design goal (explain why). Missing implementation is not NA. Use U when there is insufficient evidence, and distinguish plans from playable implementation. Score each applicable row 0 absent/broken, 1 weak, 2 partial, 3 sound, 4 exemplary. A defensible equivalent can earn full credit; do not force a literal mechanic. Confidence is separate: 0 unknown; 1 design/code evidence only; 2 limited direct observation; 3 representative, corroborated or repeatable evidence. Score a design-only assessment explicitly as planned, not delivered; never infer subjective fun from passing automated tests.

Adherence = 100 × Σ(weight × score) / (4 × Σ(scored weights)). Coverage = 100 × Σ(scored weights) / Σ(applicable weights). Confidence = 100 × Σ(weight × evidence confidence) / (3 × Σ(applicable weights)), unknown = 0; NA excluded. If denominator zero report not measurable. Report all three with counts, not one misleading composite; round to whole percentages, no claim of statistical certainty. Include evidence (build, path/line or observation), impact and recommendation, plus any limitations.

## Criteria
| ID | Principle | What good looks like | Observable check | Failure indicator |
|---|---|---|---|---|
| 01 | Risk and Reward | Make one safe option viable; a clearly signaled risky alternative gives greater upside. | Compare safe/risky routes across skilled and novice play; verify both remain rational. | Risk premium makes safety pointless. |
| 02 | Press Your Luck | Offer a voluntary cash-out of an escalating unbanked gain; failure loses the stake. | Test stopping at different stages; compare expected value and actual loss; confirm player controls banking. | Automatic banking or an always-optimal stopping point. |
| 03 | Combo Meter | Reward sustained varied success with escalating, legible feedback and a decaying window. | Try varied sequences, repetition and pauses; observe multiplier and timeout. | One repeated action maintains the streak indefinitely. |
| 04 | Perfect Timing | Ordinary execution succeeds; a readable narrow timing window grants an additional reward. | Try ordinary, early, late and precise inputs; verify cues and accessibility options. | Hidden cues or mandatory precision for basic success. |
| 05 | Pick One of Three | Present distinct, meaningful mutually exclusive options with time to decide. | Compare choices in different builds and situations; verify changed play, not only numbers. | One universally dominant choice. |
| 06 | Synergy | Allow meaningful interactions across properties or tags, including exceptional fair combinations. | Test individual effects and combinations; observe nonlinear benefits and limits. | All combinations flattened or one trivial exploit dominates. |
| 07 | Hard Counters | Use readable asymmetric strengths and weaknesses that encourage adaptation. | Compare mixed encounters and alternatives; verify disadvantage can be overcome through skill. | Outcome is predetermined before play. |
| 08 | One Resource, Two Uses | Create competing valuable uses for a constrained resource earned through play. | Try both allocations in contrasting states; measure recovery and opportunity cost. | Idle waiting or one allocation always wins. |
| 09 | Telegraphed Danger | Signal the hazard distinctly before it resolves; provide a fair response and recovery opening. | Observe cue, response window, effect and recovery from varied positions. | Indistinguishable warnings or unavoidable surprise. |
| 10 | Power Spike | Build pressure then temporarily reverse the advantage, with clear onset and expiry. | Observe before, during and after spike; check frequency and meaningful role change. | So frequent that exceptional power feels ordinary. |
| 11 | The Comeback | Offer players behind a credible chance to recover without guaranteeing victory. | Test several deficits, decreasing assistance as the gap closes, and leader experience. | Hidden leader penalties or guaranteed catch-up. |
| 12 | The Closing Space | For bounded matches, reduce useful/safe space in visible stages to drive a climax. | Measure time and warning to relocate; check that player interaction, not arbitrary zone loss, ends play. | Excessive contraction denies reasonable recovery. |
| 13 | So Close | Show truthful progress and personal best after a failed attempt, with easy re-entry. | Compare displayed progress to recorded state; observe whether players understand what to improve. | Fabricated near-misses or pressure to continue. |
| 14 | Instant Retry | Remove unnecessary friction between failure and the next useful attempt; reset state correctly. | Measure time and inputs to replay; check state and persistent progress. | Unskippable delay, repeated trivial content or corrupted state. |
| 15 | The Surprise Reward | Offer consistently worthwhile basic rewards and occasional exceptional finds; bound dry streaks. | Measure reward distribution, guaranteed floor and reveal time; verify rewards are earned in play. | Paid randomness, manipulative near-misses or empty rewards. |
| 16 | Race Your Ghost | Let a player compare current performance with a meaningful personal benchmark. | Replay a best attempt or show an equivalent live delta; verify comparison is optional/readable. | Only offering unattainable world records; obstructing play. |
| 17 | The Hidden Shortcut | Hint at an alternate route or technique requiring discovery and mastery with a real benefit. | Test discoverability without spoilers and compare time/effort to default path. | No clue, negligible payoff or mandatory secret. |
| 18 | Tension and Release | Use contrasting pressure and authentic respite, at the scale appropriate to the genre. | Trace intensity over a session; confirm quieter moments and fitting peaks. | Constant intensity or forced escalation in a cozy loop. |
| 19 | Tools That Open the World | Foreshadow an unreachable opportunity, then provide a versatile capability that changes ordinary play too. | Observe early clue, acquisition, revisit and unrelated legitimate uses. | A one-use key disguised as a tool. |
| 20 | Systems That Collide | Build coherent interoperable rules that generate fair unintended solutions. | Trace interactions across at least two other systems, test contexts and preserve safe emergent successes. | Script-only solutions, brittle exceptions, exploits that undermine fairness or persistence. |

## Review worksheet
| ID | Applicability / weight | Score / U / NA | Confidence 0–3 | Evidence | Gap and next action |
|---|---|---|---|---|---|
| 01 Risk and Reward | | | | | |
| 02 Press Your Luck | | | | | |
| 03 Combo Meter | | | | | |
| 04 Perfect Timing | | | | | |
| 05 Pick One of Three | | | | | |
| 06 Synergy | | | | | |
| 07 Hard Counters | | | | | |
| 08 One Resource, Two Uses | | | | | |
| 09 Telegraphed Danger | | | | | |
| 10 Power Spike | | | | | |
| 11 The Comeback | | | | | |
| 12 The Closing Space | | | | | |
| 13 So Close | | | | | |
| 14 Instant Retry | | | | | |
| 15 The Surprise Reward | | | | | |
| 16 Race Your Ghost | | | | | |
| 17 The Hidden Shortcut | | | | | |
| 18 Tension and Release | | | | | |
| 19 Tools That Open the World | | | | | |
| 20 Systems That Collide | | | | | |

## Worked example (illustrative)
Risk and Reward weight 2, score 3, confidence 2; Synergy weight 1, score 4, confidence 3; Telegraph Danger weight 1, U, confidence 0; Closing Space NA (no bounded match). Adherence = (6+4)/(4×3) = 83%; coverage 3/4 = 75%; confidence (4+3)/(3×4) = 58%. Missing evidence is neither a zero adherence score nor a reason to declare it irrelevant. Prioritize the evidence gap before recommending changes. Separate actual player feel from observed mechanics.
