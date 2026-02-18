# Codex skills (GitHub Actions aligned) — foldered format

Each skill lives in its **own folder** and is named `SKILL.md`:

```
<repo-or-workspace>/.agents/skills/<skill-name>/SKILL.md
```

This is why every file is called `SKILL.md`: the folder name is the skill identifier.

## Install (repo/workspace-scoped)
Copy the skill folders into:

- `<root>/.agents/skills/`

Example:
- `.agents/skills/repo-orientation/SKILL.md`
- `.agents/skills/api-contract/SKILL.md`
- ...

## Install (user-scoped, shared across projects)
Copy the skill folders into:

- `$HOME/.agents/skills/`

This is useful in polyrepo setups where you often start Codex inside sub-repos.

