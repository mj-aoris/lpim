# Install & test

## What you're installing

The **Product Interest Mapper** — a Claude skill that maps a B2B company's website to its product lines. It produces a Findings Brief (the pitch — leads with hidden offerings and gaps) and a comprehensive Product Interest Map (taxonomy + page-by-page map + JSON export). It maps the **site**, not the **traffic**.

## What's in the folder

```
product-interest-mapper/
├── SKILL.md                    ← the skill itself — start here
└── references/
    ├── scanning.md             ← sitemap traversal, path-first classification, access fallback, page buckets
    ├── interview.md            ← the Phase-2 taxonomy interview checklist
    └── output-templates.md     ← exact structure of the Brief + the Map + JSON
```

## Install (claude.ai)

1. Settings → Capabilities → Skills (or the Skills section of your plan).
2. Upload the `modules/product-interest-mapper/` folder (or a zipped release).
3. Confirm it appears as an available skill.

If your interface accepts only a single archive, zip the folder before uploading.

## First test run

In a new chat, point it at a real B2B site:

> "Map the product lines on `example-manufacturer.com` — here's their catalogue [attach or paste if you have one]."

The skill is working correctly if it:

- **Asks up front** about market/site scope (which region, which site) and output language, before scanning anything.
- **Pulls the sitemap** and enumerates the full inventory — not just the navigation menu.
- **Stops at Phase 2** and asks you to confirm the taxonomy before delivering final outputs.
- **Produces two outputs**: a short Findings Brief that leads with the most valuable finding, and the full Product Interest Map with a JSON config block.
- **Flags any blocked or unreadable pages** honestly — never guesses through them.

## Best first site to test on

A mid-size B2B site on a standard CMS (WordPress, Webflow, Drupal — anything with a real `sitemap_index.xml`), ideally with a catalogue or line-card you can supply as the primary source. That exercises the whole path: client materials → sitemap → path-first mapping → interview → Brief + Map.

The Rodicar example in [`examples/rodicar/`](../examples/rodicar/) is exactly this shape of site. Reading that example first will tell you what to expect.

## When it doesn't work

A few honest failure modes to watch for:

- **The site blocks the fetch** (403, bot-challenge, or a "200 OK" JavaScript shell with no real content). The skill should detect this and fall back to sitemap-only classification — or ask you to supply page content. If it silently produces a map of empty stubs, something has gone wrong; stop and re-run.
- **The site has no real product structure.** Some B2B sites genuinely don't surface their offerings legibly. The skill should say so plainly — that's a finding, not a failure. If it invents structure to be polite, push back.
- **B2C catalogue.** The skill will produce a map but flag that the framing fits B2B better. The findings will be weaker.

## Reporting issues

If the skill misbehaves on a real site, open an issue on the repo with the URL (if public) and what it did wrong. The skill is frozen at v1.0.0 — changes only land when real runs produce wrong or embarrassing results.
