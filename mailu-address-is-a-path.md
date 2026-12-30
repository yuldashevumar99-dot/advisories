# Mailu: an email address could steer an internal lookup

[GHSA-g2jm-w9h3-6pq2](https://github.com/Mailu/Mailu/security/advisories/GHSA-g2jm-w9h3-6pq2) · Medium · fixed in 2024.06.83

**What broke.** When mail moves through Mailu, a small helper called Podop asks an internal service questions like "may this user send as this address?". The address went straight into the path of that question. A mailbox user could write an address that changed the question itself, get a yes for someone else's domain, and have the mail signed as that domain.

**Why.** Text typed by a user became part of a path without being escaped. That's path traversal, the same family as `../../etc/passwd`. It just happened between two internal services, where people stop looking.

**The fix.** Podop now encodes the address and the kind of lookup separately, and refuses dot segments standing alone.

**Check your own code.** "It's an internal call" is not a reason to skip escaping. If a user typed it, escape it, every time it enters a path, a query or a command.

**Credit.** Found independently by [@yalinGenc704](https://github.com/yalinGenc704) and me. Coordinated by [@nextgens](https://github.com/nextgens).

| | |
|:--|:--|
| Dec 28, 2026 | Fixed release and advisory |
