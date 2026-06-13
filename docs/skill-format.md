# Skill folder format

This document defines the format for a LingTai Market skill and distinguishes a
*skill* from related kinds of content.

## The folder

A skill is one directory. Its name is kebab-case and matches the `name` in
frontmatter.

```
skills/<category>/<skill-name>/
├── SKILL.md          # required
├── scripts/          # optional — code the skill runs
├── assets/           # optional — templates, fixtures, images
└── reference/        # optional — long docs loaded only when needed
```

Only `SKILL.md` is required. Add the optional folders only when the skill
actually uses them. Keep the folder small — a skill is guidance, not a package.

## `SKILL.md`

A `SKILL.md` has two parts: **YAML frontmatter** and a **Markdown body**.

### Frontmatter

```yaml
---
name: scientific-cultivation
description: Use when a LingTai session runs late or dense to protect the
  human's energy without interrupting safe background work.
version: 0.1.0
license: MIT
---
```

| Field | Required | Notes |
|-------|----------|-------|
| `name` | yes | kebab-case, matches folder name. |
| `description` | yes | One sentence, "Use when … to …". This is the trigger. |
| `version` | yes | Semver. Start at `0.1.0`. |
| `license` | no | SPDX id. Omit to inherit the repo's MIT license. |

The `description` is read by agents at selection time to decide if the skill is
relevant, so it must describe the **trigger**, not just the topic.

### Body

The body is the instructions an agent follows once the skill is loaded. There is
no fixed schema, but good skills usually have:

- **When to use / when not to use** — sharpen the trigger.
- **The procedure** — a concrete, ordered checklist the agent can execute.
- **Guardrails** — what to avoid, edge cases, safety notes.
- **References** — pointers into `reference/` for detail, kept out of the main
  flow so the body stays short.

A full minimal example lives in
[`templates/skill/SKILL.md`](../templates/skill/SKILL.md).

## Skill vs. knowledge vs. recipe vs. core docs

These are easy to confuse. The difference is about **portability and audience**.

| Kind | Audience | Portable? | Belongs in this repo? |
|------|----------|-----------|-----------------------|
| **Skill** | Any agent, any project | Yes | **Yes** |
| **Knowledge** | One agent / one person | No | No — keep in the agent's memory |
| **Recipe** | One project's contributors | No | No — keep in that project |
| **Core LingTai docs** | LingTai users/operators | n/a | No — lives in `Lingtai-AI/lingtai` |

- **Skill** — reusable procedure with a trigger. "Use when a session runs late,
  do the energy-protection checklist." Anyone can install it.

- **Knowledge** — a fact or preference tied to one agent or human. "The user
  prefers PRs over direct pushes." Not portable; lives in agent memory, not here.

- **Recipe** — steps specific to one project's setup. "To deploy *this* service,
  run *these* scripts against *that* cluster." Useful, but only in that repo.

- **Core LingTai docs** — how the LingTai runtime, TUI, or product works. That
  is documentation for the platform itself and belongs in the main repo.

When in doubt, apply the stranger test: *could someone with no access to your
project or memory install this folder and benefit?* Only "yes" answers are
skills.
