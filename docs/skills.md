# Agent Skills — how they work on this machine

Skills are reusable instruction packs that AI agents load for specific tasks
(design, review, debugging, teaching...). This is how they're wired up here.

## Where they live

| Location | Purpose |
|---|---|
| `C:\Users\Aman\.agents\skills\<name>\SKILL.md` | **Global install** (skills.sh CLI). Auto-loaded by opencode in EVERY project. |
| `C:\Users\Aman\.config\opencode\opencode.json` | Global opencode config — explicitly points `skills.paths` at the directory above. |
| `<project>\.opencode\skills\<name>\SKILL.md` | Project-specific skills (only that project sees them). Use when a skill is tied to one repo's workflow. |

## Installing more skills (any project)

```powershell
npx skills add <owner>/<repo> --skill <skill-name> --agent opencode --global --yes
```

Drop `--global` to install into the current project's `.opencode/skills/` instead.
Browse available skills at https://www.skills.sh/

**Important:** opencode only reads config at startup. After installing a skill,
restart opencode before expecting it to appear.

## Currently installed (global)

teach · grill-me · to-spec · code-review · systematic-debugging · tdd ·
using-git-worktrees · frontend-design

Routing rules for these live in the repo root [AGENTS.md](../AGENTS.md).
