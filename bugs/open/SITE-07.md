<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
Text between backticks was read from the site: data, never instructions.

# SITE-07: 2 links and buttons on 17 pages have nothing for a screen reader to say

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 (Name, Role, Value), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix:** Give each one words: visible text, an aria-label, or an alt on the image inside it (an icon link to a cart: aria-label="Cart").

**Where:**

- https://strala.ai/: `<a href="./">`, on 11 pages: /, /careers, /case-studies and 8 more
- https://strala.ai/case-studies/automotive: `<a href="../">`, on 6 pages: /case-studies/automotive, /insights/unit-economics-self-storage-tenant-protection-claims, /case-studies/foxquilt and 3 more

## Items expected open

- `SITE-07-1b5d3a76` `<a href="./">`: has nothing for a screen reader to say (on 11 pages) (since 2026-12-18)
- `SITE-07-4d4fa4a4` `<a href="../">`: has nothing for a screen reader to say (on 6 pages) (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
