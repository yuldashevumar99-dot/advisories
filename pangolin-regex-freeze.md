# Pangolin: one regex could freeze the server for every team

[CVE-2026-151147](https://www.cve.org/CVERecord?id=CVE-2026-151147) · [GHSA-q435-g5g9-3j59](https://github.com/fosrl/pangolin/security/advisories/GHSA-q435-g5g9-3j59) · Medium · fixed in 1.28.0

Pangolin is a self-hosted reverse proxy. It stands in front of your private apps and decides who gets in.

**What broke.** A team admin could save a redirect rule with their own regex. Some regexes take almost forever on certain text. One rule like that, plus one request built to match it badly, and the server stopped answering. For every team on that server, not just theirs. The request didn't need a login.

**Why.** `matchesPath()` took the saved pattern, built it with `new RegExp()` and ran it on every request, on Node's only main thread. Nothing limited how complex the pattern was or how long the path could be. This is called ReDoS: Regular expression Denial of Service.

**The fix.** The patterns now run on RE2, a regex engine that always finishes in time proportional to the length of the text.

**Check your own code.** If a user can type a regex, a user can stop your server. Use RE2, or cap both the time and the input.

| | |
|:--|:--|
| Dec 6, 2026 | Reported |
| Dec 7, 2026 | Maintainers published the advisory |
| Dec 14, 2026 | CVE published |
