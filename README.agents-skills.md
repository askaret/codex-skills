# Agents bootstrap skills (v2)

These skills help you create and maintain `AGENTS.md` guidance for Codex.

## Where to place them
Codex scans repo-scoped skills from `.agents/skills` (from your working directory up to the repo root).  
Recommended layout:

- `<workspace-or-repo>/.agents/skills/agents-init/SKILL.md`
- `<workspace-or-repo>/.agents/skills/agents-refresh/SKILL.md`

You can also install shared skills in `$HOME/.agents/skills`.

## Intended usage
- **New repo / empty repo**: invoke `$agents-init` and answer the short questionnaire.
- **Existing repo**: invoke `$agents-init` to auto-discover commands & workflows and generate `AGENTS.md`.
- **Repo drift** (commands/workflows changed): invoke `$agents-refresh`.

## Polyrepo workspace (frontend + backend as separate repos)
Put a workspace-level `AGENTS.md` in the parent folder and optionally repo-level `AGENTS.md` in each repo.
Launch Codex from the workspace root (recommended) or launch from one repo and use `--add-dir` to include the other.


## One-time helper: agents-bootstrap-layout
This skill sets up a clean folder layout for skills + AGENTS files, especially for polyrepo workspaces:
- Creates `<root>/.agents/skills/...`
- Optionally creates repo-level `.agents/skills` symlinks back to the workspace shared skills folder
- Optionally installs shared skills to `$HOME/.agents/skills` (best when you frequently start Codex inside sub-repos)

### Windows / WSL notes
- If you work in Windows but run Codex inside WSL, prefer putting the shared skills under the WSL path and using symlinks inside each repo.
- If symlinks are painful, copy the small `.agents/skills` folders into each repo; they’re tiny and stable.

