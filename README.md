<img src="assets/found.svg" width="100%" alt="The same tile wall, with the wrong star lit up in orange">

# Receipts

Security bugs I found in open-source projects, after the maintainers fixed them. Each page says what broke, why, and what to check in your own code. No exploit code here. The links go to the maintainers' own advisories.

| Fixed in | Project | What broke | Severity | ID |
|:--|:--|:--|:--|:--|
| Dec 2026 | [Pangolin](pangolin-regex-freeze.md) | One regex could freeze the server for every team | Medium | CVE-2026-151147 |
| Dec 2026 | [Mission Control](mission-control-agent-keys.md) | One agent's key could rewrite any other agent \* | High | CVE-2026-156022 |
| Dec 2026 | [Mailu](mailu-borrowed-signature.md) | Imported mail could get another domain's signature | Medium | GHSA-mwf9-v4mm-4cqw |
| Dec 2026 | [Mailu](mailu-address-is-a-path.md) | An email address could steer an internal lookup \* | Medium | GHSA-g2jm-w9h3-6pq2 |
| Dec 2026 | [Mailu](mailu-two-paths.md) | Strangers could read where private addresses forward to \* | Medium | GHSA-jqc7-h5gc-p468 |

<sub>\* Reported by someone else too. We share the credit. Severity is the one on the maintainers' advisory.</sub>

## How I work

1. I run the project in my own lab, or in a test harness. I don't touch anyone's live server without permission.
2. I report in private, with proof and a suggested fix.
3. I write about it after the fix is out.

AI does a lot of the reading and testing. I check the proof before anything gets sent, and I say so in the report.

**Not here yet:** everything that isn't fixed. You'll see it when the maintainers are done.
