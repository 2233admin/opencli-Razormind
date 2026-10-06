# opencli-admin

Self-hosted operator console and backend for the OpenCLI research and
intelligence pipeline (Project → Workflow → Run → Records / Evidence → Delivery).
Published as `2233admin/opencli-Razormind`; the `upstream` remote
(`xjh1994/opencli-admin`) is the third-party origin of the fork.

## Commands

Verification gate, mirroring `.github/workflows/ci.yml`; run the parts that cover
what you changed:

- Quick local gate: `npm run check` (doctor, backend compile, frontend lint and
  typecheck).
- Backend: `uv sync --extra dev`, then
  `uv run pytest tests/unit tests/compat tests/integration -m "not live" --cov=backend --cov-fail-under=0`
  and `uv run ruff check backend tests`.
- Frontend (in `frontend/`, pnpm): `pnpm lint`, `pnpm exec tsc --noEmit`,
  `pnpm check:workflow-regressions`, `pnpm test:workflow-contracts`,
  `pnpm build`.
- Browser extension (in `chrome/extension-src/`, npm): `npm run typecheck`,
  `npm run build`.
- Migrations: `uv run alembic upgrade head`.
- Rust (`odp-rs/`): `cargo test --workspace` and
  `cargo clippy --workspace --all-targets -- -D warnings`.

`pyproject.toml` sets `--cov-fail-under=80`, but CI passes `--cov-fail-under=0`
because current coverage is below the floor; the floor is meant to ratchet up.

## Layout

- `backend/`: FastAPI service (Python 3.13+, SQLAlchemy, optional Celery/Redis),
  Alembic migrations, workflow runtime, MCP server.
- `frontend/`: the only production frontend (Next.js, React, Tailwind, pnpm).
- `chrome/extension-src/`: browser extension, built with nx at the root.
- `odp-rs/`: Rust ODP workspace.
- `tests/`: backend `unit`, `compat` (pinned DataFlow contract), and
  `integration` suites.
- `docs/adr/`: architecture decisions; `CONTEXT.md`: domain glossary.

## Conventions

- Keep changes small and reversible. Reuse existing project patterns and
  dependencies before adding abstractions or packages.
- Never simplify away trust-boundary validation, data-loss protection,
  security controls, or accessibility basics.
- Prefer targeted tests first, then typecheck, lint, build, integration, or
  browser smoke checks according to the risk of the change.
- Keep the repository root limited to durable product, architecture, testing,
  and agent-instruction entry points. Do not add root-level `PLAN_*`, `GOAL*`,
  `HANDOFF*`, or `AUDIT*` files; track plans and tasks in GitHub Issues.
- Never hardcode model IDs in application code, scripts, or committed runtime
  configuration; resolve the configured model through the runtime.

### Frontend styling (前端样式 — 必读)

改 `frontend/src` 下任何 UI 前, 先读 `docs/DESIGN_SYSTEM.md`（锁定版设计系统, 顶部有 30 秒速查表）。

硬规则速记:
- 背景只用 `bg-ops-black/panel/raised` 三级, 禁手写近黑 hex
- 灰阶只用 zinc; 交互色只用 primary; 状态色 emerald/amber/red/sky/violet
- 字号禁 `text-[Npx]` 任意值, 用 `text-2xs`(11px)/`text-3xs`(10px)
- 圆角: 控件 `rounded-xs`, 面板 `rounded-md`; 阴影用 `shadow-panel/overlay/drag`
- 缺 ui 原语用 `npx shadcn@latest add <x>` 拉, 禁手搓

## Change workflow

- Forward changes go through OpenSpec under `openspec/changes/`; durable
  architecture decisions go to `docs/adr/`.
- Commits use Conventional Commits (`feat(scope): ...`, `fix: ...`,
  `chore: ...`).
- Pull requests target `main` on `origin` and use
  `.github/pull_request_template.md`; link issues with `Closes #N`.
- Push only to `origin`. Never push to `upstream`.

## Agent skills

### Issue tracker

GitHub Issues on `2233admin/opencli-Razormind` (Primary). The node-kit track
lives on the secondary Gitea tracker `Curry/opencli-admin`. See `docs/agents/issue-tracker.md`.

### Triage labels

Workspace standard: one category label plus one state label per open issue. See
`docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `CONTEXT.md` plus `docs/adr/`. See `docs/agents/domain.md`.

## References

- Splitting work across agents or choosing a model lane: read
  `docs/agents/agent-routing.md`.
- Changing visual tokens or UI direction: read `docs/DESIGN_SYSTEM.md` and
  `DESIGN.md`.
- Touching system structure or module boundaries: read `ARCHITECTURE.md`.
- Checking what the product claims to do today: read
  `docs/usage/product-manual.md` and `docs/usage/product-contract-findings.md`.
