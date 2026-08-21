# Session Journal

> Updated at the end of every session. Newest first.
> Format: date · what was done · why · what was learned · what's next.

---

## 2026-08-21 · Repo birth & governance setup

**Done:**
- Installed 8 skills globally for opencode: `teach`, `grill-me`, `to-spec`,
  `code-review`, `systematic-debugging`, `tdd`, `using-git-worktrees`, `frontend-design`
  (via `npx skills add <repo> --skill <name> --agent opencode --global`)
- Created workspace root `C:\Users\Aman\Projects\` — all future project repos live here
- Initialized this repo, scaffolded Astro (minimal template), installed deps
- Wrote governance docs: AGENTS.md (Critical Teacher persona + workflow rules),
  ROADMAP.md (master plan), README.md

**Why:** The site must be both portfolio and revision material; governance files make
every future AI session follow the same teaching/discipline rules without re-explaining.

**Learned:**
- skills.sh CLI syntax and that mattpocock's `to-prd` skill was renamed to `to-spec`
- Skills install to `C:\Users\Aman\.agents\skills\` and are picked up by OpenCode globally
- `gh auth status` fails with stale PATH after fresh install — use full path or restart shell

**Next:** Build data schemas + pages, wire up GitHub Actions deploy, push, go live.
