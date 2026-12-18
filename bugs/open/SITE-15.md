<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-15: 17 pages have no main heading

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix:** Give each page one h1 naming what it shows; the site's name in the header is not it.

**Where:**

- https://strala.ai/: no h1 with words shown
- https://strala.ai/careers: no h1 with words shown
- https://strala.ai/case-studies: no h1 with words shown
- https://strala.ai/insights: no h1 with words shown
- https://strala.ai/media: no h1 with words shown
- https://strala.ai/contact-us: no h1 with words shown
- https://strala.ai/privacy-policy: no h1 with words shown
- https://strala.ai/tos: no h1 with words shown
- https://strala.ai/company: no h1 with words shown
- https://strala.ai/case-studies/automotive: no h1 with words shown
- https://strala.ai/insights/unit-economics-self-storage-tenant-protection-claims: no h1 with words shown
- https://strala.ai/case-studies/foxquilt: no h1 with words shown
- https://strala.ai/insights/ai-adoption-claims: no h1 with words shown
- https://strala.ai/tpa: no h1 with words shown
- https://strala.ai/ai-first-organization: no h1 with words shown
- https://strala.ai/case-studies/bellhop: no h1 with words shown
- https://strala.ai/insights/building-ai-for-insurance: no h1 with words shown

## Items expected open

- `SITE-15-01b46819` /insights/building-ai-for-insurance: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-02130d0a` /tos: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-036e4fbf` /contact-us: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-14f00b51` /insights: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-3b8f626a` /media: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-46598c6d` /case-studies: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-6f2df19c` /tpa: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-70ed2cd3` /careers: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-74f42fb2` /ai-first-organization: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-8357c236` /case-studies/foxquilt: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-aa69c139` /insights/unit-economics-self-storage-tenant-protection-claims: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-acbdd8d5` /case-studies/automotive: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-b672af3b` /company: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-cddf3cee` /insights/ai-adoption-claims: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-d75867c4` /privacy-policy: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-e609e419` /case-studies/bellhop: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-ffaee1b2` /: has no main heading (h1) with words (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
