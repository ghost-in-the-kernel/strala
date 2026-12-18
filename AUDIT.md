# Automated site review: strala.ai

17 pages of `https://strala.ai`, read on 2026-12-18 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

**1 major, 1 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on.

## What this review checked

Of 41 checks, 37 ran on this crawl; 4 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load
- Links that send visitors from https to http
- Links to other sites that lead nowhere
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (4 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail: not confirmed
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source: not confirmed

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 19 addresses. 2 addresses of them were not linked from any page the crawl read. By kind of address, the most unseen first:

- `/*` 12 listed, 10 read, 0 linked but not read, 2 not seen; e.g. `/subrogation`, `/switch-tpa`
- `/case-studies/*` 3 listed, 3 read, 0 linked but not read, 0 not seen
- `/insights/*` 3 listed, 3 read, 0 linked but not read, 0 not seen
- `/` 1 listed, 1 read, 0 linked but not read, 0 not seen

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-07 2 links and buttons on 17 pages have nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 \(Name, Role, Value\), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details open>
<summary>2 links and buttons</summary>

- `/` \`\<a href="./"\>\`, on 11 pages: /, /careers, /case-studies and 8 more
- `/case-studies/automotive` \`\<a href="../"\>\`, on 6 pages: /case-studies/automotive, /insights/unit-economics-self-storage-tenant-protection-claims, /case-studies/foxquilt and 3 more

</details>

## minor SITE-15 17 pages have no main heading

**Why it matters.** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix.** Give each page one h1 naming what it shows; the site's name in the header is not it.

<details>
<summary>17 pages</summary>

- `/` no h1 with words shown
- `/careers` no h1 with words shown
- `/case-studies` no h1 with words shown
- `/insights` no h1 with words shown
- `/media` no h1 with words shown
- `/contact-us` no h1 with words shown
- `/privacy-policy` no h1 with words shown
- `/tos` no h1 with words shown
- `/company` no h1 with words shown
- `/case-studies/automotive` no h1 with words shown
- `/insights/unit-economics-self-storage-tenant-protection-claims` no h1 with words shown
- `/case-studies/foxquilt` no h1 with words shown
- `/insights/ai-adoption-claims` no h1 with words shown
- `/tpa` no h1 with words shown
- `/ai-first-organization` no h1 with words shown
- `/case-studies/bellhop` no h1 with words shown
- `/insights/building-ai-for-insurance` no h1 with words shown

</details>

## minor SITE-24 2 security headers no page sends: unconfirmed \(what every free site checker reports\)

**Why it matters.** Each header closes off one way the site could be misused \(a downgrade to http, a script slipped in, the site framed in another to trick a click\). A missing one is a weaker defence, not a sign the site has been attacked; security reviews ask for them, and each costs a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Content-Security-Policy.

<details open>
<summary>2 missing headers</summary>

- `/` no page of the site sends Content-Security-Policy \(without it, nothing limits which scripts a page may run\)
- `/` no page of the site sends X-Frame-Options or frame-ancestors \(without it, another site can frame the page to trick a click\)

</details>

## minor SITE-25 The server says which software and version it runs `(Framer/4dbe766`\): unconfirmed \(what every free site checker reports\)

**Why it matters.** A version number tells an attacker which known holes to try, without having to look; it helps no visitor.

**Likely fix.** Turn off the version in the server's configuration \(nginx: server\_tokens off; Apache: ServerTokens Prod; PHP: expose\_php = Off\). Behind a CDN or a storage service, the header is that service's: remove or rewrite it in the CDN's response headers.

<details open>
<summary>1 header</summary>

- `/insights/building-ai-for-insurance` server: `Framer/4dbe766`

</details>

## info SITE-39 2 links to other sites did not answer the crawler, or did not resolve from this computer: unconfirmed \(many sites block automated visitors\); open each in a browser

**Why it matters.** Many sites block an automated visitor, or answer it slowly, while they answer a person: the crawler cannot tell a site that turned it away from one that is down, so this is not said as a fact. A name that did not resolve may be this computer's name lookup failing for a while, not the site gone.

**Likely fix.** Open each in a browser. If it does not load there either, point the link at where the page lives now, or take it out.

<details open>
<summary>2 links</summary>

- `https://insnerds.com/news/stralas-timon-gregg-on-why-2027-is-when-claims-buyers-demand-outcomes` its name did not resolve from this computer \(try again later\); linked from /media; only in a closed part of the page
- `https://iloveclaims.com/claims_essentials/claimstech-the-pitch-2025-strala-reimagining-the-tpa-model-with-ai-powered-claims-resolution/` answered 502, asked twice; linked from /media; only in a closed part of the page

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
