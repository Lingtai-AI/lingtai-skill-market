# xiaohongshu-zhihu-login — evaluation stub

Source proposal: <https://github.com/Lingtai-AI/lingtai/issues/173>

This folder is intentionally an **evaluation stub**, not an accepted ready-to-install LingTai skill.

The original proposal describes Playwright-based login-state establishment and content fetching for Xiaohongshu and Zhihu using QR-code login and persistent browser profiles. That can be useful, but it also crosses several sensitive boundaries:

- authenticated user accounts;
- persistent browser profiles;
- cookies, local/session storage, and anti-automation controls;
- website terms of service and rate limits;
- private content that may not be safe to store in a reusable public skill.

## Safety checklist before this can become a skill

A future implementation must satisfy all of the following before being accepted here:

1. **No credential handling by agents** — agents must not receive, print, store, or ask for passwords, cookies, MFA codes, recovery codes, or long-lived tokens.
2. **Human-controlled login** — any QR-code or browser login happens in a human-controlled browser session, with the agent only observing explicitly exported non-secret artifacts if needed.
3. **Profile isolation** — browser profiles are per-user and per-project, never committed, never copied into reports, and never treated as portable skill assets.
4. **Terms and rate limits** — document the relevant platform rules and require conservative, user-visible fetch limits.
5. **Official interfaces first** — prefer official APIs, exports, MCPs, or user-provided public URLs when available.
6. **Audit trail** — every fetch/action should be visible to the user and easy to stop.
7. **No anti-detection arms race** — do not frame the skill as bypassing platform automation detection.
8. **Data minimization** — capture only what the user explicitly requested, and do not persist private content in the skill folder.

Until these conditions are met, this proposal should remain an evaluation note rather than an installable `SKILL.md`.
