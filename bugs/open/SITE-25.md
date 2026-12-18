<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-25: The server says which software and version it runs (Framer/4dbe766): unconfirmed (what every free site checker reports)

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A version number tells an attacker which known holes to try, without having to look; it helps no visitor.

**Likely fix:** Turn off the version in the server's configuration (nginx: server_tokens off; Apache: ServerTokens Prod; PHP: expose_php = Off). Behind a CDN or a storage service, the header is that service's: remove or rewrite it in the CDN's response headers.

**Where:**

- https://strala.ai/insights/building-ai-for-insurance: server: Framer/4dbe766

## Items expected open

- `SITE-25-16bb9fb7` server: says `Framer/4dbe766` (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
