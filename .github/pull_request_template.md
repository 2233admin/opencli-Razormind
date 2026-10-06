## Summary

<!-- What changed and why, in one short paragraph. -->

## Linked issue

<!-- Closes #N when this PR delivers the issue, Relates to #N otherwise, or "none". -->

## Validation

<!-- Commands you ran and their results. Tick only what you ran; delete lines that do not apply. -->

- [ ] `npm run check`
- [ ] Backend: `uv run pytest tests/unit tests/compat tests/integration -m "not live" --cov=backend --cov-fail-under=0`
- [ ] Backend lint: `uv run ruff check backend tests`
- [ ] Frontend (`frontend/`): `pnpm lint && pnpm exec tsc --noEmit && pnpm check:workflow-regressions && pnpm test:workflow-contracts && pnpm build`
- [ ] Extension (`chrome/extension-src/`): `npm run typecheck && npm run build`
- [ ] Migrations: `uv run alembic upgrade head`
- [ ] Rust (`odp-rs/`): `cargo test --workspace && cargo clippy --workspace --all-targets -- -D warnings`

## Risk and rollback

<!-- What could break and how to revert. "Docs only" is a valid answer. -->
