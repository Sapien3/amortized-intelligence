# amortized-intelligence

A [Claude Code skill](https://code.claude.com/docs/en/skills) encoding one doctrine:

> **Spend frontier-model tokens at design time. Compile them into durable artifacts — harnesses, rubrics, evals, skills — that cheap models execute at near-zero marginal cost.**

Frontier tokens are capex; cheap tokens are opex. The expensive engineer writes the program once; the program runs forever. The harness is the moat; the model is the CPU.

## What's inside

- **[`SKILL.md`](SKILL.md)** — the doctrine itself: the one law, a three-condition *compile test* (recurrence, stationarity, verifiability), the four artifacts in build order (evals first), three compile rules that each map to a documented failure mode, the maintenance flywheel, and a session-end ritual: *what judgment did this session exercise that dies as chat?*
- **[`references/sources.md`](references/sources.md)** — the evidence and lineage: DSPy/GEPA compile-with-strong-run-with-weak results, harness-vs-model benchmark analysis, cascade/routing economics, and the two caveat papers the compile rules are built from (down-tier prompt transfer failure; cheap judges that barely read what they grade).

The doctrine is deliberately honest about its own limits: "infinite zero cost" is wrong — it's software economics, with drift, Goodhart, and escalation residue as the recurring maintenance bill.

## Install

```bash
git clone https://github.com/Sapien3/amortized-intelligence ~/.claude/skills/amortized-intelligence
```

Claude Code picks it up automatically; the skill triggers when a session does recurring-shaped work, closes after substantive judgment, weighs a model downgrade, or authors any skill/harness/rubric/eval.

## Provenance

Distilled from research into prompt-compilation frameworks, cascade economics, and frontier-lab guidance (all cited in `references/sources.md`), then validated the way the doctrine itself demands: a cold comprehension drill on the cheapest model tier before shipping.

This repo practices what it preaches — it exists because a frontier-model session's judgment was compiled into an artifact instead of dying as chat.

## License

MIT — [Bahaa Rizk](https://github.com/Sapien3)
