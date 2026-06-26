# Scanning & classification reference

How to enumerate a site's full inventory and classify its pages for taxonomy-building. Used in Phase 1.

## The goal: enumerate the COMPLETE catalogue — the sitemap is the means

The non-negotiable job is to enumerate **every in-scope page** — the whole inventory, including the long tail the nav and catalogue omit. The sitemap (whatever shape it takes) is just the fastest way to get there.

**Find the sitemap.** Check `/sitemap.xml`, `/sitemap_index.xml`, and `<domain>/robots.txt` (it usually names the sitemap).

**Many structured sites split the sitemap BY CONTENT TYPE** — products, pages, posts/blog, collections/categories, projects/case-studies, locations. The exact names and structure depend entirely on the platform (WordPress/WooCommerce, Shopify, headless/custom, enterprise CMS…), so don't expect any particular filenames. When the sitemap *is* typed, use it two ways:

1. **Triage** — the type tells you how to *handle* a batch of pages, because each type tends to classify differently:
   - **Products** → the catalogue long tail. Often classifiable by URL path alone (see "Path-first"). Usually the bulk of the inventory.
   - **Pages** → corporate + solution/service landing pages. Mixed; needs per-URL judgment. Where the service/solution lines and the orphans/legacy live.
   - **Projects / case-studies / portfolio** → high value: evidence for solution/service lines, and a good source for seeing which offerings appear together in real engagements.
   - **Categories / collection indexes** → IDX (structural index pages), low content value; note but don't treat as lines.
   - **Posts / blog** → content magnets; classify by content, often reclassify apparent "orphans" as line evidence.
   - **Locations / local** → usually store-locator (CORP).

2. **BUT a sitemap type is NOT a taxonomy line.** This is the same trap as "nav = taxonomy," one layer down. `products` tells you "these are products," not "this is the *[specific line]*." The type helps you *find and group* pages; it does not define the product-interest taxonomy and may not map to it at all. Derive lines from the path/content/client materials — never from the sitemap's own structure.

**If the sitemap is flat, untyped, or absent** → you lose the free triage, but the goal is unchanged: enumerate the complete inventory anyway (flat sitemap = classify each URL directly; no sitemap = fall back to homepage + nav to enumerate sections, and state that coverage is nav-limited and will miss the long tail).

**Multiple domains / regional sites** → do NOT assume they share one taxonomy. Per the market-scope question (Phase 1), confirm whether they're one scope or several; regional offerings often genuinely differ. Enumerate each in-scope domain completely; keep them separable.

State which parts of the sitemap you pulled and which you skipped, so coverage is honest.

## Path-first classification (try the URL BEFORE reading content)

For structured product sites, the URL path is frequently a clean, free classifier. For example, a path like `/products/{line}/{subcategory}/{item}/` means the **segment after the products root IS the line.** Hundreds of products can map with zero page reads. Always try this first on product URLs — the exact path shape varies by site (`/shop/`, `/productos/`, `/catalog/`…); what matters is whether a category segment is present.

- **Path is informative** (structured category in the path) → classify by path, high confidence, no fetch needed. The second path segment is a ready-made **evidence/sub-type layer** for free.
- **Path is uninformative** (generic slug, flat `/p/12345`, or a blog like `/blog/2026/03/a-how-to-article`) → THEN read content. A content-rich post maps by what it's *about*, not its path.

The earlier guidance "read content, not just URLs" is right for blogs and wrong for structured catalogues. Resolve it this way: **path-first where the path carries the line; content-fallback where it doesn't.**

## What to extract when you DO read a page
- URL / path
- Title + main headings (H1/H2) — strongest subject signal
- A short read of the body: what offering, and what does it want the reader to do?
- Any explicit line/product name — preserve verbatim (client terminology)

## Access failures & fallback (sites that block or starve the fetch)

Many B2B sites — especially large or enterprise ones — block or degrade automated access. **Detecting this and degrading honestly is mandatory; silently mapping a blocked page is the worst outcome** (you produce a confident map of nothing). Watch for four cases:

- **Hard block** — 403, a bot-challenge/CAPTCHA page, or a WAF interstitial (Cloudflare, Akamai, DataDome). You get no real content. (dnb.com is a classic example.)
- **Soft block (the dangerous one)** — the fetch "succeeds" (200 OK) but returns a near-empty stub, a cookie/consent wall, or a "please enable JavaScript" shell. It *looks* like a page but carries no offering content. **Never classify from a stub.** Signatures: very short body, boilerplate-only text, a single "enable JS" line, identical content across different URLs.
- **JS-rendered content** — modern SPA sites (React/Vue/Angular) serve an empty HTML skeleton; the real content loads client-side and the fetch never sees it. Common on B2B SaaS. Signature: HTML with little text but lots of `<script>`/`<div id="root">`.
- **Robots/ToS restriction** — the site permits fetch but disallows crawling. For a consultant running this for a client, note it; it's a permission question, not just a technical one.

**Fallback ladder — try in order, and at every rung be explicit about what's covered vs not:**

1. **Sitemap-only mapping.** The sitemap XML is very often served even when the pages themselves are blocked — and for structured product sites, **path-first classification needs no page reads at all** (this is exactly how the path-first method works: the URL path carries the line). A blocked site is frequently still fully mappable at the product level from the sitemap alone. Try this first; it dodges most blocks entirely.
2. **User-supplied content.** For the pages that *do* need a content read (blogs, generic slugs, solution pages) but are blocked, ask the user to paste or upload the page text. Classify what they provide; flag the rest as unread.
3. **Open access — ONLY if the user controls the site.** This branch applies when it's the user's own site or their client's, and they can change its access. They cannot "open" a third party's site (e.g. dnb.com) — so offer this only when ownership is established. Options to suggest:
   - Allowlist the crawler/fetcher (IP or user-agent) in the WAF/firewall, temporarily.
   - Provide a staging or pre-protection URL.
   - Lift bot protection for a short window during the scan.
   - Hand over an export/sitemap dump or the page content directly.

**Honest reporting (mandatory).** Every blocked or unread page is a **coverage gap**, not a guess. In the coverage report, state plainly: which pages/sections were unreadable and why (hard block / soft stub / JS-rendered / not supplied), and what the map was built from instead (e.g. "sitemap + path-first for products; 14 solution pages unread due to bot protection — supply content to complete"). This ties directly to the inventory gate: a blocked page is an *unread* page and must be flagged, never silently mapped.

## Page outcome buckets (richer than line / orphan)

Every page resolves to ONE of:
- **A line** — maps to an offering (use your taxonomy's own line codes).
- **Magnet → line evidence.** Educational/SEO/intro content that *looks* orphan but pulls toward a line (e.g. an intro/explainer article about a topic the company sells equipment for → that line; a "regulations" or "how-to" post → the line it implies). **Before calling anything an orphan, ask: is this a magnet for a line?** Reclassification from apparent-orphan to evidence is expected, not exceptional.
- **Orphan (true).** Real, current content mapping to no sellable line — sponsorship, brand, generic. Report as gap or noise.
- **CORP / out of scope.** About, contact, legal, careers, account/cart, store locator.
- **IDX.** Category/index pages — structural, not a line.
- **DEAD / legacy.** Stale, discontinued, demo, or test pages (old campaign lines, leftover theme demos, `/sample-page/`, `/test/`, discontinued product lines). **Distinct from orphan:** orphans are current content with no offering; DEAD is junk to exclude. Exclude from the map AND surface as a site-hygiene finding (dilutes crawl budget, can mis-fire downstream).

## Reading the site as a diagnostic

While scanning, capture legibility signal for the coverage report:
- Does every line have real, distinct pages, or do lines collapse into one vague root with no sub-structure?
- **Lines in client materials with ZERO pages** (the highest-value finding — in B2B, an offering with no web presence is demand a competitor captures: a buyer researching it finds nothing and leaves; e.g. a full catalogue line absent from both nav and product sitemap). Cross-check the client's material against the inventory explicitly; frame as lost pipeline.
- Capabilities on the site that are in NO line (e.g. a service or capability page with no matching offering line) — a missing line or an unsold service; raise with the human.
- Duplicate/legacy versions of the same line page — pick a canonical URL at config time.
- A clean nav over a messy inventory — the dangerous case; the mess is the finding.
