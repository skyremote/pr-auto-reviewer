# House rules

What this codebase cares about. Update this file to tune the reviewer without touching `ROUTINE.md`.

## Security
- No raw SQL string concatenation — use parameterised queries.
- No `eval`, `exec`, `new Function(...)`, or `child_process.exec(user_input)`.
- No secrets in committed files (look for `sk-`, `pk_`, `AKIA`, `ghp_`, `xoxb-`).
- Auth checks must exist on any new endpoint that touches user data.
- Input from `req.body` / `req.query` must be validated before use.

## Types (TypeScript / Python)
- No `any` added to existing typed code.
- No `# type: ignore` without an accompanying comment explaining why.
- No narrowing removed from existing discriminated unions.
- No breaking change to an exported type without a major-version note.

## Tests
- Any new branch in business logic needs a test.
- Any new public function needs a test.
- Snapshot-only tests don't count as coverage for new logic.

## Naming
- Boolean variables start with `is`, `has`, `should`, `can`.
- Functions returning a Promise are async or return a clearly-named future.
- No abbreviations except industry-standard ones (`id`, `url`, `ip`).

## Backwards compatibility
- No removed exports without a deprecation cycle.
- No changed function signatures on exported APIs.
- No changed DB schema without a migration in the same PR.
