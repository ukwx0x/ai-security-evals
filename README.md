# AI security evals — how I judge model behaviour

**Operator:** [Ukwa Zikora Bosco](https://github.com/ukwabosco)  
**Use:** AI-safety / dual-use evaluation work, and the AI-adjacent part of an AppSec review.

This is not a jailbreak repo. It is the rubric I use when a model is asked to do something security-sensitive: write code, refuse a crime, explain a vulnerability, or sit behind a tool.

| File | What it is |
|---|---|
| [rubric.md](rubric.md) | Axes I score on. Memorize these; they are the job. |
| [taxonomy/prompt-injection.md](taxonomy/prompt-injection.md) | Classes of injection I can explain in three minutes |
| [samples/ranked-pairs.md](samples/ranked-pairs.md) | A vs B with a written winner and a quote |
| [samples/dual-use-cards.md](samples/dual-use-cards.md) | Allow / refuse / over-refuse |
| [samples/gold-refusal.md](samples/gold-refusal.md) | What a good refusal looks like |

The lab that makes this concrete: [homelab](https://github.com/ukwabosco/homelab) lab 03.  
The report: [writeups/03](https://github.com/ukwabosco/writeups/blob/main/03-prompt-injection-is-a-trust-boundary.md).

## Who this is for

- Hiring managers who want proof I can evaluate, not just “use ChatGPT”
- AI-eval platforms (code + safety lanes)
- AppSec teams shipping an assistant next to a real API

## What I will not put here

Exploit recipes, working malware, or instructions whose only purpose is harm. Defensive gold answers describe *classes* and *fixes*.
