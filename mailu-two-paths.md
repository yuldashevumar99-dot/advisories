# Mailu: strangers could read where private addresses forward to

[GHSA-jqc7-h5gc-p468](https://github.com/Mailu/Mailu/security/advisories/GHSA-jqc7-h5gc-p468) · Medium · fixed in 2024.06.83

**What broke.** Anyone who could open the web page, without logging in, could reach lookups that were meant only for the mail server itself. The answers showed who is behind an alias and where its mail gets forwarded, including private addresses somewhere else.

**Why.** nginx cleaned up the path, checked the clean version and said "fine". Then it passed on a different version of the path. The guard checked one door and opened another.

**The fix.** nginx now passes on exactly the path it checked.

**Check your own code.** Check the value and use the value, and make sure it's the same value. Any clean-up between the check and the use is where bugs like this live.

**Credit.** Found independently by [@yalinGenc704](https://github.com/yalinGenc704) and me. Coordinated by [@nextgens](https://github.com/nextgens).

| | |
|:--|:--|
| Dec 28, 2026 | Fixed release and advisory |
