# Repository conventions

## Repo summary
- Name: TODO
- Purpose: TODO (1-2 lines)
- Primary stack: TODO

## Golden commands (must match CI)
> Prefer copying commands from `.github/workflows/*` and `package.json` scripts.

### Build
- `TODO`

### Test
- `TODO`

### Lint / Format
- `TODO`

### Run / Dev
- `TODO`

## CI quality gates (GitHub Actions)
- Workflows: `TODO` (list workflow filenames or key job names)
- Required checks: `TODO` (tests, lint, build, CodeQL, etc.)

## Conventions
- API contracts: prefer additive changes; coordinate breaking changes.
- Error shape: use Problem Details when applicable.
- Logging/telemetry: structured logs; no secrets; correlate requests.

## Security & secrets
- Never commit secrets (keys, tokens, connection strings).
- Prefer OIDC and short-lived credentials in workflows.
- Keep dependencies minimal; ask before adding production deps.

## Output expectations (when finishing a task)
- Summary
- Commands run (with results)
- Tests added/updated
- Manual verification steps
