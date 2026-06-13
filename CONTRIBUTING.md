# Contributing a skill

Thank you for sharing a skill. This guide covers how to add one and what
reviewers look for.

## Workflow

1. **Check it belongs here.** The skill must be portable and reusable — useful
   in more than one project for more than one person, with no private context.
   If it only helps your own project, keep it there. See
   [README.md](README.md#what-belongs-here-and-what-does-not).

2. **Pick a category.** One of `safety-guardrails`, `web-workflows`,
   `research`, `productivity`, `integrations`, `examples`. If none fit, open an
   issue to propose a new category before adding it.

3. **Create the folder.**
   `skills/<category>/<skill-name>/SKILL.md`, using kebab-case for the name.
   Start from [`templates/skill/SKILL.md`](templates/skill/SKILL.md).

4. **Fill in frontmatter and body** (see below and
   [docs/skill-format.md](docs/skill-format.md)).

5. **Add the skill to the index** in
   [`skills/README.md`](skills/README.md).

6. **Open a pull request.** Describe what the skill does, what it requires, and
   why it is portable. Link any related main-repo issue.

## Required structure

```
skills/<category>/<skill-name>/
├── SKILL.md          # required
├── scripts/          # optional
├── assets/           # optional
└── reference/        # optional
```

### Required frontmatter

```yaml
---
name: my-skill                 # kebab-case, matches the folder name
description: Use when <trigger> to <outcome>.   # one sentence, starts with "Use when"
version: 0.1.0                 # semver
license: MIT                   # SPDX id; omit to inherit the repo license
---
```

`description` is the most important field. It is the trigger an agent reads to
decide whether to load the skill, so write it as *"Use when X to Y."*

## Review criteria

A skill is accepted when a reviewer can confirm all of these:

- **Portable** — works outside your machine and project. No hard-coded user
  paths, no `/Users/you/...`, no machine-specific assumptions.
- **Safe** — contains no secrets, credentials, cookies, session state, or
  personal data. Does not ask agents to handle MFA / recovery codes. See
  [SECURITY.md](SECURITY.md).
- **Self-contained** — everything the skill needs is in the folder or clearly
  listed as a prerequisite. It does not depend on hidden private files.
- **Documented prerequisites** — any required tools, accounts, or env vars are
  listed up front, with how to obtain them.
- **No brittle private paths** — references repo-relative or configurable paths,
  not absolute paths to someone's home directory.
- **Respects terms** — any website or API the skill touches is used within its
  terms of service and anti-automation policy. Login/scraping skills get extra
  scrutiny (see the [evaluation stub example](skills/web-workflows/xiaohongshu-zhihu-login/README.md)).

## Migrating proposals from the main repo

Skill and documentation proposals were historically filed against
[`Lingtai-AI/lingtai`](https://github.com/Lingtai-AI/lingtai). **When such a
proposal is a reusable skill, move it here:**

1. Open a PR in this repo with the skill folder.
2. Reference the original issue (e.g. `Lingtai-AI/lingtai#178`).
3. Once merged, close the main-repo issue with a link back to the new skill.

This keeps the core repo focused on the runtime and keeps community skills
discoverable in one catalog.
