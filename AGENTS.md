# Agent guide

Short note to agents (Claude Code, Codex, etc.) working inside this repo.

This repo follows the [agentskills.io specification](https://agentskills.io/specification).

## Repo shape

- `skills/` — first-party skills, MIT licensed. Safe to modify, refactor, or add to.
- `vendor/` — git submodules of third-party skills. **Do not edit.** Changes here
  should go upstream via the respective repo's PR flow, then pulled in via
  `git submodule update --remote vendor/<name>`.

## Adding a first-party skill

1. Create `skills/<kebab-name>/SKILL.md` with spec-compliant frontmatter:
   ```yaml
   ---
   name: <kebab-name>         # Must match directory. Lowercase, hyphens only, ≤64 chars
   description: >-            # ≤1024 chars. What it does AND when to trigger
     <one-line purpose>. USE WHEN: <trigger contexts>.
     Trigger words: <comma-separated keywords>.
   license: MIT
   metadata:
     author: liubozh
     version: "0.1.0"
   ---
   ```
2. Keep `SKILL.md` under ~500 lines. Deep docs → `references/`, executables → `scripts/`,
   templates → `assets/`.
3. Validate: `npx skills-ref validate ./skills/<kebab-name>` (from agentskills/agentskills).
4. Add a row to `README.md` under the skills table.

## Adding a vendored skill

```bash
git submodule add https://github.com/<owner>/<repo>.git vendor/<name>
```

Then verify `vendor/<name>/LICENSE` exists and note its terms in the commit message.

## License rules

- New files under `skills/` inherit the repo's MIT license. Declare `license: MIT`
  in each skill's frontmatter so downstream `skills add` consumers see it.
- Do not copy content from `vendor/` into `skills/` without reviewing the source
  license and adding attribution.
