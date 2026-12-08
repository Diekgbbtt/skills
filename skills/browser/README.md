# Browser

Steel cloud-browser skills, vendored from the steel-skills marketplace set. Not promoted in the plugin.

- **[steel-browser](./steel-browser/SKILL.md)** — Run live web tasks (JavaScript pages, forms, screenshots, login flows) through a real Steel cloud browser via the Steel CLI.
- **[steel-developer](./steel-developer/SKILL.md)** — Write reusable code, scripts, and docs against Steel SDKs, REST APIs, Playwright, Puppeteer, and Stagehand.
- **[steel-reliability](./steel-reliability/SKILL.md)** — Fix unreliable Steel automations: bot detection, CAPTCHA loops, proxy failures, and identity problems.
- **[steel-session-debugging](./steel-session-debugging/SKILL.md)** — Diagnose a failed Steel session from metadata, browser logs, agent logs, traces, and replay links.
- **[steel-skill-creator](./steel-skill-creator/SKILL.md)** — Turn a recurring browser workflow into a reusable, parameterized agent skill.

Handoff chain: a failed live task goes `steel-browser` → `steel-session-debugging`; evidence of bot detection goes on to `steel-reliability`.
