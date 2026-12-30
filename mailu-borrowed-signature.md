# Mailu: imported mail could get another domain's signature

[GHSA-mwf9-v4mm-4cqw](https://github.com/Mailu/Mailu/security/advisories/GHSA-mwf9-v4mm-4cqw) · Medium · fixed in 2024.06.83

Mailu is a self-hosted mail server. One server can host many domains, and it signs outgoing mail with DKIM so other servers can trust who sent it.

**What broke.** Mailu can pull mail in from an outside account and scan it again locally. That mail was treated as if the server had written it. So a mailbox user who controlled the outside mail could get a real signature for a different domain on the same server.

**Why.** The imported mail came in through a path that was trusted, and trusted mail gets signed. Nobody had told that path which mail was really local.

**The fix.** Imported mail now has its own internal door. It gets scanned there, and it never gets signed.

**Check your own code.** A trusted path is only safe for the things it was built for. If you send something new through it, ask what the path will do for it.

| | |
|:--|:--|
| Dec 26, 2026 | Reported |
| Dec 28, 2026 | Fixed release and advisory, two days later |

Coordinated by [@nextgens](https://github.com/nextgens).
