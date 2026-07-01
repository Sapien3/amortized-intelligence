# Evidence and lineage (researched 2026-07-01)

Load this only when the doctrine's claims need backing (skeptical reader, design review,
or updating the skill against newer evidence).

## The compile-with-strong / run-with-weak pattern, implemented

- **DSPy MIPROv2** — https://dspy.ai/api/optimizers/MIPROv2/ — the API itself splits
  `prompt_model` (expensive, writes instruction candidates) from `task_model` (cheap,
  executes). Output is a frozen, serializable program. 10–40% lift over hand prompts.
- **DSPy GEPA** (ICLR 2026, arXiv:2507.19457) — https://dspy.ai/getting-started/gepa-optimization/ —
  strong `reflection_lm` reads a small student's traces and evolves its prompts. A nano-class
  student went 78.1%→90.1%, **beating the unoptimized frontier model** (82.4%). Shopify:
  GPT-5 task moved to a GEPA-optimized small Qwen, ~75x cheaper, ~2x more reliable.
- **Ancestors**: APE (arXiv:2211.01910), OPRO (arXiv:2309.03409 — "take a deep breath" was
  machine-compiled; up to +50% on BBH tasks).
- **Anthropic prompt improver** — https://claude.com/blog/prompt-improver — Claude authors
  the prompt artifact; Haiku's accuracy +30% on a classification test.

## Harness dominates model

- **SWE-bench scaffolding analysis** —
  https://particula.tech/blog/agent-scaffolding-beats-model-upgrades-swe-bench — same model
  swings 22+ points across harnesses; swapping the six best frontier models moves <1 point.
  Sonnet 4.5 in a custom scaffold (52.7%) beat Opus 4.5 in Anthropic's (52.0%).
- **SkillsBench** — Haiku + curated skill files outperformed Opus 4.5 on domain tasks.
- **Jeremy Daer via Simon Willison** — https://simonwillison.net/2026/Jan/17/jeremy-daer/ —
  wrap a capability in a CLI once and Haiku-tier models reliably do what only strong models
  could do via raw APIs.

## Routing / cascade economics

- **FrugalGPT** (arXiv:2305.05176) — up to 98% cost reduction at GPT-4 quality.
- **RouteLLM** (LMSYS, arXiv:2406.18665) — ~85% cost cut keeping ~95% of GPT-4 quality;
  strong model needed on only ~14% of queries; routers survive model swaps.
- **Cascade double-pay** (arXiv:2605.06350) — escalate-on-failure pays the cheap model before
  every escalation; a pre-generation router (a compiled artifact) often beats it.
- **Anthropic advisor tool** (beta advisor-tool-2026-03-01) — Haiku executes, escalates hard
  decisions to Opus: Haiku 19.7%→41.2% at 85% lower cost than Sonnet alone. Escalation and
  amortization are complements: amortize the stationary 95%, escalate the residual.

## The two caveats (they are compile rules 1 and 2)

- **Down-model transfer failure** (arXiv:2507.03620) — prompts optimized on a strong model
  did not improve a cheaper model in an empirical DSPy study → compile with the target in
  the loop, scored on the eval.
- **Cheap judges barely read** (arXiv:2606.28050, Adobe) — judging attends to context 3–5x
  less than generating; self-evaluation lost to generation on 3 of 4 QA benchmarks →
  drills-not-diffs, hidden holdouts, frontier audits. Rubric reward-hacking testbed: CHERRL
  (arXiv:2606.04923).

## The lost tweet (origin of this skill)

Exact tweet never found (X poorly indexed). Closest candidates:
- https://x.com/Steve8708/status/2064847460208701729 — /efficient-fable skill: "Fable keeps
  the hard calls... Lighter agents do the repeatable heavy passes."
- https://x.com/JoshuaChronos/status/2065453883124580462 — Fable-as-manager model triage.
- https://x.com/ziwenxu_/status/2065899500682551702 — leaked Fable 5 system prompt on
  Opus 4.8 ≈ "90% of the real thing... half the magic was never the weights."
- Fullest written version: https://yage.ai/share/claude-advisor-tool-en-20260609.html

## End-to-end worked template

- **Arize "prototype big, ship small"** —
  https://arize.com/blog/how-to-ditch-your-frontier-model-for-an-slm/ — frontier model builds
  success criteria + golden evals; smallest model that passes ships; gaps closed with
  few-shot prompts and post-hoc validation. A local 3B model matched Sonnet at ~zero cost.
- **Anthropic model-selection doctrine** —
  https://platform.claude.com/docs/en/docs/about-claude/models/choosing-a-model — start with
  the most capable model, build evals ("the most important step"), then downgrade models
  over time with greater workflow optimization.
