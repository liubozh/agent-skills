# agent-skills

[![Agent Skills](https://img.shields.io/badge/agent--skills-v0.1.0-blue)](https://agentskills.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

A collection of [Agent Skills](https://agentskills.io/) for Volcengine cloud services — built for
Claude Code, Copilot, Cursor, Codex, and other [skills-compatible agents](https://agentskills.io/clients).

Skills follow the open [agentskills.io specification](https://agentskills.io/specification).
Inspired by [antfu/skills](https://github.com/antfu/skills).

## Structure

```
agent-skills/
├── skills/           # First-party skills (MIT)
│   ├── volcengine-tos/     # Object storage — upload, presigned URLs, image processing
│   └── volcengine-dcdn/    # CDN auth signatures & origin configuration
└── vendor/           # Third-party skills (git submodules; original licenses preserved)
```

- **`skills/`** — written by me, MIT-licensed along with this repo.
- **`vendor/`** — upstream skills pulled in as submodules. Each submodule keeps
  its own `LICENSE`; consult that file before redistributing.

## Install

Use the [`skills` CLI](https://github.com/vercel-labs/skills) (recommended):

```bash
# Install a single skill globally (into ~/.claude/skills/)
npx skills add liubozh/agent-skills --skill=volcengine-tos -g

# Install all skills in this repo
npx skills add liubozh/agent-skills --skill='*' -g

# Project-level (into ./.claude/skills/)
npx skills add liubozh/agent-skills --skill=volcengine-tos
```

Works with other agentskills.io-compatible agents too (Cursor, Codex, Copilot,
Goose, etc.) — the CLI auto-detects your agent's skill directory.

Or clone manually for development:

```bash
git clone --recursive https://github.com/liubozh/agent-skills.git
ln -s "$(pwd)/agent-skills/skills" ~/.claude/skills
```

## Skills

### First-party (`skills/`)

| Skill | Description |
|-------|-------------|
| [volcengine-tos](skills/volcengine-tos/) | Volcengine TOS object storage — S3-compatible, language-neutral. File upload/download, presigned URLs, object key design, server-side image processing (`x-tos-process`), and 5 deployment scenarios (public/private × CDN). Python reference implementation included. |
| [volcengine-dcdn](skills/volcengine-dcdn/) | Volcengine DCDN/CDN — Type-A/B/C URL auth signatures (MD5-based, language-neutral), origin configuration (private TOS bucket, HTTPS origins), cache key setup, anti-hotlinking. Companion to `volcengine-tos` for production deployments. |

### Third-party (`vendor/`)

Add a third-party skill as a submodule — the repo's original license is preserved:

```bash
git submodule add https://github.com/<owner>/<repo>.git vendor/<name>
git commit -am "Add <name> skill"
```

_None yet — add your first with the command above._

## License

- Code and skills under `skills/` and the repo itself: [MIT](./LICENSE)
- Skills under `vendor/`: each submodule retains its upstream license. Read the
  `LICENSE` file in each `vendor/<name>/` directory before redistribution.

## Contributing

Skills in `skills/` follow the [agentskills.io spec](https://agentskills.io/specification):

```
skills/<name>/
├── SKILL.md          # Required. See frontmatter below
├── references/       # Optional. Deep docs loaded on demand
├── scripts/          # Optional. Executable code the agent can invoke
└── assets/           # Optional. Templates, images, schemas
```

Minimum `SKILL.md` frontmatter:

```yaml
---
name: <kebab-name>          # Must match directory name. Lowercase + hyphens, ≤64 chars
description: >-             # ≤1024 chars. Include what it does AND when to trigger
  <one line>. USE WHEN: <contexts>. Trigger words: <keywords>.
license: MIT                # Optional but recommended
metadata:                   # Optional
  author: <you>
  version: "0.1.0"
---
```

Keep `SKILL.md` under ~500 lines (progressive disclosure: push depth into `references/`).
Validate with [`skills-ref validate ./skills/<name>`](https://github.com/agentskills/agentskills/tree/main/skills-ref).
