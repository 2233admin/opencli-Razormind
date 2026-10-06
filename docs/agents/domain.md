# Domain docs

How agents use this repo's domain documentation. This repository uses a single domain context.

## Before exploring, read these

- `CONTEXT.md` at the repo root: the glossary.
- `docs/adr/`: decision records that touch the area you are about to change.

If either is missing, proceed without flagging it. `/domain-modeling` creates them when a term or decision is actually resolved.

Do not introduce a `CONTEXT-MAP.md` or per-package contexts unless the repository becomes a genuinely independent multi-product monorepo.

## Use the glossary's vocabulary

Name domain concepts with the `CONTEXT.md` term in issue titles, proposals, test names, and code. A term the glossary lists under `_Avoid_` is a synonym to replace. A concept with no entry is either invented language (reconsider it) or a real gap (note it for `/domain-modeling`).

## Flag decision conflicts

When your output contradicts a decision record, say so explicitly instead of overriding it:

> _Contradicts ADR-0004 (dangerous control actions never auto-execute), but worth reopening because…_

Several ADR numbers in `docs/adr/` are shared by two records (for example two `0012-*` files). Cite an ADR by its full file name when the number alone is ambiguous.
