---
name: product-interest-mapper
version: 1.0.0
description: Map a B2B company's website to its product lines — discover the offerings (the taxonomy) from the site and any client-supplied materials, then classify every page to a line, producing a reviewed product-to-page map plus the findings it reveals (hidden lines, orphans, dead pages). Built for B2B sites (manufacturers, industrial suppliers, B2B services and SaaS), where offerings are sales conversations. Use this skill whenever someone wants to map a B2B website's pages to product lines, build a product/offering taxonomy from a site, audit which pages map to which offering, categorize product pages, or asks "which products is this site about and where does each one live." Trigger even when the user doesn't say "taxonomy" explicitly — phrases like "categorize our product pages," "map our site to our product lines," or "which offerings does this site cover and where" all call for this skill.
---

# Product Interest Mapper

## What this skill does

This skill produces a **product interest map** for a **B2B company**: a list of its **product lines / offerings** (the *taxonomy*), plus a **page → line association** for every relevant page on its website — so you can see, at a glance, which offerings the site covers and exactly where each one lives. It also surfaces what the map reveals: offerings with no web presence, pages that map to nothing, and dead/legacy clutter.

**This is built for B2B.** It assumes offerings are *sales conversations* — product lines, solutions, and services that a sales team owns and a buyer researches before contact. That assumption shapes everything: how lines are defined (by sales motion, not just category), what the findings mean (a hidden line is *lost demand a competitor captures*), and what questions the interview asks. Pointed at a B2C catalogue (fashion, consumer retail), it will still produce a map, but the framing — and the value — are tuned for B2B. If a site is clearly B2C, say so and note the fit is weaker.

The result comes as **two outputs**: a short **Findings Brief** that leads with what's most valuable (hidden offerings, gaps, dead clutter) — the thing you hand a decision-maker — and a comprehensive **Product Interest Map** (the full taxonomy, the page-by-page map, and a machine-readable config block for a spreadsheet/CRM/any downstream system). The Brief is the readable surface; the Map is the evidence underneath it.

**What it is NOT:** not a lead scorer, not a crawler-in-a-box, not an analytics tool. It does not read visitor behaviour — it maps the *site*, not the *traffic*. It is a guided discovery method that turns a website + the client's own product knowledge into a reviewed, structured taxonomy and page map.

The honest division of labour: the AI is good at *reading pages and proposing groupings* (the easy, visible part). The hard, valuable part is getting the taxonomy *right* for this specific business — which is why this skill is **guided, exposes its own reasoning and confidence, and stops for human review before delivering anything.** Never present the map as authoritative; present it as a reviewable draft.

## Core principles (read before starting)

1. **Guided, not one-shot.** Three phases: gather → build & review → deliver. There is a **hard stop** after the build phase. Do not produce final deliverables until the human has reviewed and confirmed the taxonomy *and* its page associations.
2. **Taxonomy and page associations are reviewed together**, in one artifact — a line and the pages assigned to it are the same judgement, so the reviewer fixes both at once (rename a line, move a page, split a line that's really two).
3. **Always expose confidence and reasoning.** Every page assignment carries a confidence level and a one-clause reason. This costs an expert reviewer nothing (they skim) and saves a non-expert from trusting a wrong call. Low-confidence and orphan pages are surfaced, never buried.
4. **Client terminology is sacred. Translate the wrapper, preserve the payload.** Product-line names are the client's real commercial terms and must be preserved **verbatim** in every language — they become config values and labels. Translate report prose into the user's language; never translate line names, and never translate the config block. (See "Language handling".)
5. **An unreadable / illegible site is a finding, not a failure.** If pages can't be classified because the site doesn't express its offerings legibly, say so plainly — that is a real, reportable outcome (and, in a consulting context, the start of a separate remediation conversation). Do not invent structure that isn't there.
6. **Navigation is layout, not taxonomy.** How a site groups offerings in its menus is a design choice, not a claim about how its offerings relate. Never infer tiers or hierarchies from nav structure — default to flat peer lines and ask the human about any grouping. (See Phase 2, step 2.)
7. **Map the inventory, not the menu.** The deliverable is *every in-scope page* with an assignment — not a tidy product structure lifted from the nav. The navigation is a curated, optimistic view; the real site almost always holds pages the nav omits (orphan landing pages, old campaigns, ranking blog posts, search-only product pages, dead lines nobody removed). The map has to cover *those* pages too. Enumerate the full page inventory first (sitemap / crawl), then map each page. Use the nav only to help *name and validate* lines, never as the list of what pages exist. **Where inventory and nav diverge, that divergence is a primary finding** — a clean menu over a messy site is the most dangerous case because it looks finished. The mess is the point, not noise to smooth over.

## Phase 1 — Gather Information

Goal: get enough to draft a taxonomy. Two inputs matter, and **their priority is not equal** — see below.

**Primary source — client business materials (the spine).** Ask for these *first* and treat them as authoritative for *what the lines are*:
- A **catalogue, line-card, price list, product index, brochure, or deck** — whatever states the company's actual offering structure in its own words and naming.
- Internal context the site can't reveal: how the offering is *really* organised, what's sold as a component vs a built product vs an engineered project, what the lines are *called* internally.

This is the spine of the taxonomy, not a nice-to-have. In practice the taxonomy comes *from these materials* and the site scan is reconciled *against* them — not the reverse. A scan alone produces a plausible-but-wrong draft; the client's own materials plus the interview (Phase 2) are what make it correct. If the user has no such materials, say plainly that the result will be weaker and lean harder on the interview.

**Secondary source — the website**, for the page inventory and to reconcile against the materials:
- **Website URL(s)** — homepage and sitemap. Multiple domains/subdomains are fine.
- **Scope signals** — which sections matter, which to ignore (careers, legal, press, login). Default to product/solution/resource sections; exclude obvious non-offering pages.

**Output language** — ask explicitly; default to the language the user is writing to you in. Do not infer from the site.

**Market / site scope — ask explicitly, before scanning.** A company often runs several regional sites (`company.com`, `company.fr`, `company.co.jp`) whose offerings genuinely *differ* — not just translation: a line may exist in one market and not another (regulatory, maturity, demand), be named or bundled differently, or be discontinued in one region. So ask: **which market's offering are we mapping — one site, or several?** And if several: **one combined taxonomy, or separate taxonomies per market?** Default to treating each market site as its **own scope with its own taxonomy** unless the user confirms the offering is genuinely uniform across them. Blindly merging regional sites produces a taxonomy that matches *no real market* — over-counting lines that exist in only one and blurring lines that are really market variants. Treat this as a correctness requirement, not a scoping nicety.

**Inventory is a GATED step — enumerate it, don't skip to the interesting part.** The taxonomy work is more engaging than page enumeration, so there is a strong pull (for humans and AI alike) to map the *nav* or the *catalogue* and quietly never pull the full page list. Resist it. The full inventory is required, because the map has to cover *every* page, including the long tail the nav and catalogue omit.
- With web-fetch: **pull the sitemap index first and traverse it as a typed tree** — it points to child sitemaps by content type (products, pages, projects/case-studies, categories, posts), and *each type classifies differently*. For structured product URLs, **try path-first classification** (a path like `/products/{line}/...` → the path segment IS the line; hundreds map with no page reads); fall back to reading content only where the path is uninformative (blogs, generic slugs). Remember a sitemap *type* is not a taxonomy line — it helps you find and group pages, not define the taxonomy. See `references/scanning.md`.
- Without fetch: ask the user for the sitemap/full URL list plus key page text; note that a nav-only or partial list misses the long tail.
- **If the site blocks or starves the fetch** (403/bot-challenge, or a "200 OK" stub/JS-shell with no real content): do NOT classify from a stub — that silently maps nothing. Fall back: sitemap-only + path-first first (often dodges the block entirely), then user-supplied page content, then — only if the user controls the site — temporarily opening access. Flag every unread page in coverage. See `references/scanning.md` → "Access failures & fallback".
- **Hard rule: Phase 3 may not deliver without either a real full inventory or an explicit "inventory incomplete — here's what's missing" flag on the output.** Never present a nav- or catalogue-only map as if it were complete.

Read `references/scanning.md` for sitemap discovery, scope heuristics, and what to extract per page. Read `references/interview.md` for the Phase 2 question checklist.

## Phase 2 — Build & Review (the hard stop)

Build the draft taxonomy with page associations and **present it for review. Then stop.**

**The build is an interview, not a touch-up.** The taxonomy is *negotiated with the user*, not generated and rubber-stamped. Each answer can reshape the model (e.g. "these catalogue lines are *parts*, the website shows *solutions* — keep them separate"; "this one line is really sold as a bundle of several"; "merge these two near-duplicate sections"). Drive the recurring questions deliberately — don't wait for the user to volunteer them. Read `references/interview.md` for the checklist and work through the relevant ones.

1. **Derive the taxonomy.** If client-supplied lines exist, use them as the skeleton and map pages onto them; add a *proposed* line only when the site clearly shows an offering the client's list missed — and flag it as inferred. If no client list exists, infer lines by clustering pages by offering, and mark the whole taxonomy as inferred / needs-confirmation. Preserve client naming verbatim.
2. **Do not promote navigation/layout groupings into taxonomy structure.** A site's menus, sections, or headings (e.g. "Products" vs "Special Solutions") are *layout choices*, not an asserted relationship between offerings. Never silently infer a hierarchy, tier, or parent-child structure from how the nav is grouped. When the site groups offerings into sections, treat the relationship as an **open question for the human**, not a resolved fact: are these separate lines, sub-types of another line, or the same lines sold through a different motion? Default to a **flat list of peer lines** and ask. Lines may freely be products *or* services — "workshop furniture" and "custom installation service" are equally valid peer lines. (This is a common failure: seeing two menus and imposing a two-tier model the site never claimed. Ask instead.)
3. **Associate every in-scope page** to exactly one line, or to a non-line bucket (magnet → a line / orphan / IDX / CORP / DEAD — see `references/scanning.md`). Each association gets a **confidence** (high / medium / low) and a **one-clause reason**.
4. **Surface the diagnostics**, don't bury them:
   - **Orphans vs magnets.** A *magnet* is educational/SEO content that doesn't sell anything directly but pulls a reader toward a line (an "intro to AdBlue" article points at the Urea line; a "used-oil disposal fines" post points at Anticontaminación). Before calling a page an orphan, ask whether it's a magnet — if so, reclassify it as evidence for that line. Only content that points at no offering at all is a true orphan. This reclassification is expected, not exceptional.
   - **DEAD / legacy** — stale demos, discontinued lines, test pages (`/sample-page/`, old campaign pages). Distinct from orphans (which are current). Exclude from the map *and* report as a site-hygiene finding.
   - **Lines with zero pages** — a line in the client's materials that has NO pages in the inventory (absent from nav AND products). The highest-value finding: in B2B, an offering with no web presence is *demand a competitor captures instead* — a buyer researching it finds nothing and moves on. Cross-check client materials against the pulled inventory explicitly, and frame it as lost pipeline, not just a content gap.
   - **Capabilities with no line** — something the site sells/shows that fits no line (e.g. a machining page). Missing line or unsold service — raise with the human.
   - **Low-confidence assignments** — the pages most worth a human eye.
   - **Inventory vs nav divergence** — pages the nav omits; nav links resolving to nothing. A clean menu over a messy inventory is the dangerous case.
   - **Coverage gaps** — pages/sections unread, lines with few/zero supporting pages, ambiguous overlaps.
5. **Present using the Phase 2 review template** in `references/output-templates.md`. Then explicitly invite changes: renaming lines, reassigning pages, splitting or merging lines, confirming or dismissing inferred lines and orphans, and resolving any navigation-grouping question from step 2. **Apply the user's edits and re-present if changes are substantial. Do not move to Phase 3 until the user confirms.**

## Phase 3 — Deliver

Only after confirmation. Produce **two separate outputs**, using the templates in `references/output-templates.md`:

1. **Findings Brief** (the pitch) — short, stranger-facing, **leads with the most valuable finding** (a hidden line = lost pipeline; a buried or scattered line; site-hygiene drag). Each finding: what, why it matters in business terms, and a pointer into the Map for evidence. This is the artifact that earns a conversation. Never invent findings to impress — an honest "the site is well-structured, here's the map" is a valid Brief.
2. **Product Interest Map** (the deliverable) — comprehensive: the confirmed taxonomy, the full page → line map (confidence + reasons), the diagnostics (the evidence behind the Brief), the coverage report, and the machine-readable config block (the data export). Line names verbatim regardless of language.

**One spine, not two disconnected docs.** Every claim in the Brief must be traceable to the evidence in the Map — the Brief is the readable surface of the rigorous map underneath. Never ship the Brief as floating assertions.

The **config block** inside the Map is a fenced JSON export (stable English keys, client line names as values, never translated) for import into a spreadsheet, CRM, or any downstream system.

Read `references/output-templates.md` for the exact structure of both outputs.

## Language handling (applies throughout)

- **Report prose, explanations, findings text** → user's chosen language.
- **Product-line names / client terminology** → verbatim, every language. "Soldadura TIG" stays "Soldadura TIG"; "AdBlue" stays "AdBlue". These become config values and labels; translating them silently breaks the mapping.
- **The config block** → never translated. English keys, client names as values.
- When in doubt about whether a term is "client terminology" or "ordinary prose," treat proper product/brand/line names and anything that will appear as a config value as sacred; translate the connective tissue around them.

## Deferred to v2 (mention if relevant, don't build unless asked)

- **Alternate export formats (CSV / Excel).** The JSON config block is the source of truth; CSV and XLSX are *projections* of it. The v2 export to offer is a **flat page→line map** — one row per page (url, line, confidence, reason) — which is what a client actually opens in a spreadsheet. Do NOT try to serialize the whole nested config into flat rows; that's awkward and low-value. Flat page-map export only, generated from the same data with the spreadsheet tooling, when asked.
- **Visit-data weighting.** This skill deliberately uses site **content** + client info, not visitor behaviour. Behaviour is *who looked* — a separate concern from mapping what the pages *are*. The map is a prerequisite for any behaviour-based analysis, but it is not that analysis.

## A note on operators

The same discovery serves two operators: an **internal employee** at a self-serve company, or **a consultant** running it for a client. The task is identical; the difference is how much the reviewer can be trusted to catch errors. That is exactly why confidence, reasoning, and the review hard-stop are non-negotiable — they let the same honest artifact serve both, protecting the non-expert without slowing the expert (who just skims and confirms).
