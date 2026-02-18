# Workspace conventions (multi-repo)

## Repos
- Backend: `./backend` (or `./<name>-backend`)  # TODO adjust
- Frontend: `./frontend` (or `./<name>-frontend`) # TODO adjust
- Shared: `./shared` (optional) # TODO

## How to work in this workspace
- Commands are repo-local: run backend commands from the backend folder and frontend commands from the frontend folder.
- For cross-cutting changes, prefer launching Codex from the workspace root so it can see both repos.

## Golden commands (must match each repo's CI)
### Backend (.NET)
- Restore: `dotnet restore`
- Build: `dotnet build`
- Test: `dotnet test`
- Run: `TODO` (e.g. `dotnet run --project src/Api/Api.csproj`)

### Frontend (Node)
- Install: `npm ci` (or `pnpm i`)  # TODO
- Build: `npm run build`
- Test: `npm test` (or `npm run test`)
- Dev: `npm run dev` (or `npm start`)

## Cross-repo rules
- Prefer backward-compatible API changes.
- If breaking changes are required, update backend + frontend together and document the change.

## CI quality gates
- Backend workflows: `TODO`
- Frontend workflows: `TODO`

## Output expectations (when finishing a task)
- Summary
- Commands run (with results)
- Tests added/updated
- Manual verification steps
