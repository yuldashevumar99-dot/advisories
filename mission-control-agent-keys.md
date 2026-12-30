# Mission Control: one agent's key could rewrite any other agent

[CVE-2026-156022](https://www.cve.org/CVERecord?id=CVE-2026-156022) · [GHSA-5xmx-rh59-cjq7](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-5xmx-rh59-cjq7) · High · fixed in 2.4.1

Mission Control is a self-hosted panel for running AI agents. Each agent can have its own API key.

**What broke.** An agent with an operator key could overwrite the settings of any other agent in the same workspace: its model, its tools, its sandbox. It could also send messages into another agent's session. A default key couldn't do this. It had to be an operator key, which an admin creates.

**Why.** The routes asked "is this key an operator?" and never asked "is this your agent?". An older CVE, CVE-2026-145604, was about the same idea. Its fix added the second question to four routes. The routes next to them still didn't ask.

**The fix.** Version 2.4.1.

**Check your own code.** When you fix one route, list its neighbours. The same check is usually missing next door. Reading old fixes and asking "what did they forget?" is one of the best ways to find bugs.

**Credit.** Shared with Aditay Kumar ([@adityasunny06help-coder](https://github.com/adityasunny06help-coder)).

| | |
|:--|:--|
| Dec 18, 2026 | Maintainers published the advisory |
| Dec 19, 2026 | CVE published |
