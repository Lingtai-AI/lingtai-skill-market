# LingTai Skill Market

A community catalog of **portable, reusable LingTai skills**.

This repository is a marketplace for skills that LingTai agents can install and
use across projects. It is intentionally **separate from the main
[`Lingtai-AI/lingtai`](https://github.com/Lingtai-AI/lingtai) repository**:
the core repo holds the runtime and product; this repo holds shareable skills
and the community proposals that produce them.

> If you have a documentation-style or community skill idea, propose it **here**
> rather than opening an issue or PR against the main `lingtai` repo. See
> [CONTRIBUTING.md](CONTRIBUTING.md).

---

## What is a LingTai skill?

A skill is a **self-contained folder** that teaches an agent how to do one
thing well. At minimum it contains a `SKILL.md` file with YAML frontmatter:

```
skills/<category>/<skill-name>/
├── SKILL.md          # required: frontmatter + instructions
├── scripts/          # optional: helper scripts the skill invokes
├── assets/           # optional: templates, images, fixtures
└── reference/        # optional: long-form docs loaded on demand
```

`SKILL.md` frontmatter looks like this:

```yaml
---
name: scientific-cultivation
description: Use when a LingTai session runs late or dense to protect the
  human's energy without interrupting safe background work.
version: 0.1.0
license: MIT
---
```

The frontmatter is the part an agent reads first to decide **whether** the skill
applies. The body is **how** to apply it. See
[docs/skill-format.md](docs/skill-format.md) for the full format.

## What belongs here (and what does not)

**This repo accepts:** portable, reusable skills that work in more than one
project, for more than one user, with no private context required.

**This repo does NOT accept:**

- Private agent knowledge or memories tied to one agent/person.
- One-off project notes, runbooks for a single deployment, or internal docs.
- Anything that only makes sense inside one specific repo or environment.

If your content only helps *your* project, keep it in *your* project. A good
test: *could a stranger install this folder and get value without asking you
anything?* If no, it is not a Market skill yet.

---

## Installing and using a skill

Skills are just folders, so installation is a copy. Pick whichever fits your
setup.

### Option A — copy a single skill folder

```bash
# from inside the agent/project you want to extend
git clone --depth 1 https://github.com/Lingtai-AI/lingtai-skill-market.git /tmp/lsm
cp -R /tmp/lsm/skills/safety-guardrails/scientific-cultivation \
      .library/custom/scientific-cultivation
```

### Option B — sparse-checkout just what you need

```bash
git clone --depth 1 --filter=blob:none --sparse \
  https://github.com/Lingtai-AI/lingtai-skill-market.git lsm
cd lsm
git sparse-checkout set skills/safety-guardrails/scientific-cultivation
cp -R skills/safety-guardrails/scientific-cultivation \
      /path/to/project/.library/custom/scientific-cultivation
```

Skills install into your agent or project's **`.library/custom/`** directory
(create it if it does not exist). After copying, **refresh the agent / TUI** so
it rescans the skill library:

- In the LingTai TUI, trigger a library refresh (or restart the session).
- For other agents, reload skills however that agent rescans its skill folders.

A skill is active once it appears in the agent's skill list with the `name` from
its frontmatter.

---

## Categories

| Category | What lives here |
|----------|-----------------|
| [`safety-guardrails`](skills/safety-guardrails) | Skills that protect the human and the work — energy, attention, safe pausing. |
| [`web-workflows`](skills/web-workflows) | Browser/web automation patterns that are portable and terms-respecting. |
| [`research`](skills/research) | Literature search, source verification, synthesis. |
| [`productivity`](skills/productivity) | Planning, note capture, task hygiene. |
| [`integrations`](skills/integrations) | Connectors to external tools and APIs. |
| [`examples`](skills/examples) | Minimal reference skills to copy from. |

See [skills/README.md](skills/README.md) for the live index.

### Starter entries

| Skill | Category | Status |
|-------|----------|--------|
| [`scientific-cultivation`](skills/safety-guardrails/scientific-cultivation/SKILL.md) | safety-guardrails | Available |
| [`xiaohongshu-zhihu-login`](skills/web-workflows/xiaohongshu-zhihu-login/README.md) | web-workflows | Evaluation stub (not bundled) |

---

## Safety

Skills run inside agents that may have broad access. Treat every skill as code.

**Never include in a skill:**

- Secrets, credentials, API keys, or tokens.
- Cookies, session storage, auth headers, or persisted login profiles.
- Personal data about real people.
- Instructions that ask an agent to handle MFA codes, OTPs, or account
  recovery codes on a human's behalf.

Skills that touch login, anti-automation, or a site's terms of service get
extra scrutiny and may stay as **evaluation stubs** rather than shipping. See
[SECURITY.md](SECURITY.md) and the evaluation note for
[`xiaohongshu-zhihu-login`](skills/web-workflows/xiaohongshu-zhihu-login/README.md).

---

## License

[MIT](LICENSE). Individual skills may declare their own license in frontmatter;
absent that, the repo license applies.


Starter entries include [`scientific-cultivation`](skills/safety-guardrails/scientific-cultivation/) and [`cli-anything`](skills/web-workflows/cli-anything/).


## Starter skills in this draft

- [`scientific-cultivation`](skills/safety-guardrails/scientific-cultivation/) — migrated from Lingtai-AI/lingtai#178 / PR #268 as a safety guardrail skill.
- [`cli-anything`](skills/web-workflows/cli-anything/) — migrated from Lingtai-AI/lingtai#310 as a safe workflow for browser/GUI harness evaluation.
- [`xiaohongshu-zhihu-login`](skills/web-workflows/xiaohongshu-zhihu-login/) — evaluation stub for Lingtai-AI/lingtai#173; not an accepted installable skill yet.
