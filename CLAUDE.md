@AGENTS.md

## Claude Code only

Route requests to the installed gstack skills through the Skill tool; when in doubt, invoke the skill.

- Ideas `/office-hours`; strategy `/plan-ceo-review`; architecture `/plan-eng-review`; full review `/autoplan`
- Design `/design-consultation`, `/plan-design-review`, `/design-review`
- Bugs `/investigate`; QA `/qa` or `/qa-only`; diff review `/review`
- Ship or PR `/ship` or `/land-and-deploy`, within the push rules in `AGENTS.md`
- Save or resume context `/context-save`, `/context-restore`; backlog-ready spec or issue `/spec`
