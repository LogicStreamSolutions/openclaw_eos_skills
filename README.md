# EOS L10 Skills for OpenClaw

This repo now uses OpenClaw-compatible skill format: one folder per skill with a `SKILL.md` file.

## Skill folders

- `l10-facilitator/SKILL.md`
- `l10-participant/SKILL.md`

## Supporting file

- `l10_state.example.json` (copy/mount as `/l10_state.json` for all agents)

## How to use

1. Assign `l10-facilitator/SKILL.md` prompt to exactly one facilitator agent.
2. Assign `l10-participant/SKILL.md` prompt to each non-facilitator agent.
3. Customize participant placeholders before use:
   - `[ROLE]`, `[ROLE SCOPE]`, `[MY_MEASURABLES]`, `[MY_ROCKS]`, `[AGENT_NAME]`, `[DEFAULT_TODO_TYPES]`
4. Add all agents to the same private Telegram group.
5. Start with facilitator trigger:

```text
[L10 START] - 60 min simulated - Strict token mode ON
[SEGUE] - 1 min - @AgentA @AgentB @AgentC reply now: "Present. <one-sentence status>"
```
