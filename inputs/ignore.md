# Paths and patterns to skip

The reviewer never comments on files matching these.

## Lockfiles / generated
- `package-lock.json`
- `yarn.lock`
- `pnpm-lock.yaml`
- `poetry.lock`
- `Cargo.lock`
- `**/dist/**`
- `**/build/**`
- `**/.next/**`
- `**/__generated__/**`
- `**/*.generated.{ts,js,py}`

## Vendored / fixtures
- `**/vendor/**`
- `**/fixtures/**`
- `**/__fixtures__/**`
- `**/snapshots/**`
- `**/*.snap`

## Docs-only changes are reviewed lightly
(Flag only factual errors, never style.)
- `**/*.md`
- `docs/**`
