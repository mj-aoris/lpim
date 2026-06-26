# Product Interest Mapper

**Status:** v1.0.0 — frozen.
**Part of:** [LPIM](../../README.md) (Live Product Interest Mapping).

A Claude skill that maps a B2B company's website to its product lines.

---

## What it does

Pulls a B2B site's full sitemap, classifies every in-scope page to a product line (or to a non-line bucket — orphan, magnet, dead clutter), and produces two outputs:

1. A short **Findings Brief** — leads with what's most valuable (hidden lines, gaps, dead clutter). The artifact you hand a decision-maker.
2. A comprehensive **Product Interest Map** — the full taxonomy, every page mapped with confidence and reasoning, plus a machine-readable JSON config block for downstream systems.

It maps the **site**, not the **traffic**. It does not score visitors and does not read behaviour — that's the job of later LPIM modules. The mapper is the foundation they all build on.

## How it behaves

The skill is **guided, not one-shot.** Three phases: gather → build & review → deliver.

- It asks about scope (which market, which site) and output language **before** scanning.
- It pulls the sitemap and enumerates the full inventory — not just the navigation.
- It **stops at Phase 2** and asks you to review the taxonomy before producing final outputs. The taxonomy is *negotiated* with you, not handed down.
- Every page assignment carries a confidence level and a one-clause reason.
- Pages it couldn't read are flagged honestly — never guessed through.

## What's in this folder

```
product-interest-mapper/
├── SKILL.md                    ← the skill itself — start here
└── references/
    ├── scanning.md             ← sitemap traversal, path-first classification, access fallback, page buckets
    ├── interview.md            ← the Phase-2 taxonomy interview checklist
    └── output-templates.md     ← exact structure of the Brief, the Map, and the JSON export
```

## Install

1. Download this folder (or the release zip from the [Releases page](https://github.com/mj-aoris/lpim/releases)).
2. Upload it as a skill in your Claude environment (Settings → Capabilities → Skills).
3. In a new chat: *"Map the product lines on `example-manufacturer.com` — here's their catalogue [attach if you have one]."*

Full install notes and what to watch for on the first run: [`docs/install-and-test.md`](../../docs/install-and-test.md).

## See it in action

The [Rodicar example](../../examples/rodicar/) — a 250-page Spanish industrial site where the mapper surfaced a full product line (Anticongelante) absent from the navigation, the catalogue, and the product section. That finding is exactly what the mapper is built to catch.

## Known limits

- **Best fit:** B2B sites where offerings are sales conversations.
- **Weak fit:** B2C consumer retail. Produces a map, but the framing fits B2B better.
- **Requires a real sitemap.** Sites with no `sitemap_index.xml` or that block fetches will degrade to a partial map; the skill will flag this rather than fake completeness.

## Feedback

If the mapper misbehaves on a real site, open an issue with the URL (if public) and what it did wrong. The skill is frozen at v1.0.0 — changes only land when real runs produce results worth changing it for.
