# LPIM — Live Product Interest Mapping

A modular system for understanding which product lines a B2B company offers, which pages on its website cover them, and — eventually — which visiting accounts care about which lines.

Built by [Mickael Jauneau](https://aoris.co) at Aoris Digital.

---

## The teaser

A 250-page industrial site in Spain. Nine product lines in the catalogue.

The Product Interest Mapper pulls the full sitemap, classifies every page, cross-checks against the catalogue, and produces a finding the site owner did not know:

> **One full product line — Anticongelante (antifreeze) — has zero product pages on the website.** Not in the navigation. Not in the product section. Only mentioned, in passing, inside three project case studies. Yet the company *does* install antifreeze systems.
>
> That is a line of business with no web presence. A buyer researching "antifreeze dispenser industrial Spain" finds nothing and goes to a competitor. That is not a content gap. That is lost pipeline.

The full Rodicar worked example is in [`examples/rodicar/`](./examples/rodicar/).

---

## The system

LPIM is a **family of modules** that share one data spine: the *product line*. Each module does one job, well, and feeds the next.

| Module | Status | What it does |
|---|---|---|
| **[Product Interest Mapper](./modules/product-interest-mapper/)** | ✅ v1.0.0 | Maps a B2B website to its product lines. Discovers the taxonomy from the site and the client's own materials, classifies every page, and produces a Findings Brief + Product Interest Map. |
| Visit Qualifier | 🚧 not shipped | Reads visit-level behaviour against the map and infers which line(s) a visiting account is interested in. |
| Interest Accumulator | 🚧 not shipped | Aggregates visit-level signals into per-account interest over time, with decay. |
| Downstream Writer | 🚧 not shipped | Writes accumulated interest back to the source CRM / sales tools as structured fields. |

**Today, only the mapper is shipped.** The rest is deliberately not built yet. The mapper is useful on its own — it produces findings worth a meeting — and it is the prerequisite for everything else. Build the foundation, prove it, then build on top.

The honest reason for shipping this way: a public artifact that a stranger can run, get something out of, and want to talk about is worth more right now than an internally complete system nobody has seen.

---

## What's in this repo

```
lpim/
├── modules/
│   └── product-interest-mapper/    ← the shipped module
├── examples/
│   └── rodicar/                    ← worked example: the Anticongelante finding
├── docs/
│   └── install-and-test.md         ← install + first-run notes
├── README.md                       ← this file
└── LICENSE                         ← MIT
```

Start with [`examples/rodicar/`](./examples/rodicar/) if you want to see what an output looks like. Start with [`modules/product-interest-mapper/`](./modules/product-interest-mapper/) if you want to install and run it.

---

## Quick start

You'll need access to Claude with skills enabled (claude.ai Pro/Team/Enterprise, or the API with skills support).

1. Download the [`modules/product-interest-mapper/`](./modules/product-interest-mapper/) folder, or grab the release zip.
2. Upload it as a skill in your Claude environment.
3. In a new chat, point it at a real B2B site:

   > "Map the product lines on `example-manufacturer.com` — here's their catalogue [attach if you have one]."

Full install and first-run notes: [`docs/install-and-test.md`](./docs/install-and-test.md).

---

## What this system is good for — and what it isn't

**Good for:**
- B2B manufacturers, industrial suppliers, B2B services, B2B SaaS.
- Sites where the offering is a *sales conversation* — product lines, solutions, and services a sales team owns and a buyer researches.
- Messy real sites with long tails, dead campaigns, legacy clutter, and offerings the navigation hides.

**Weak fit:**
- B2C consumer retail (fashion, e-commerce catalogues organised by season/garment/brand). The mapper will produce a map, but the framing won't suit the buying motion.

**Not what it is:**
- Not a lead scorer *(yet — that's the Visit Qualifier module, not shipped)*.
- Not a crawler-in-a-box.
- Not an analytics tool.
- Not one-shot — the mapper stops mid-process for human review, deliberately. The taxonomy is *negotiated* with you, not handed down.

---

## Status

**v1.0.0 — Product Interest Mapper.** The mapper is frozen. The Rodicar example is in the repo. Further worked examples in non-industrial B2B verticals will land as they're produced. The rest of the LPIM family will land in subsequent major releases, when each module has been proven on real work.

If you run the mapper on your own site and want to share the result (good, bad, or surprising), that helps everyone — open an issue or send it directly.

---

## License

MIT. Use it, modify it, ship it, build on it. See [LICENSE](./LICENSE).

---

## Want this run on your site?

The mapper is free — point Claude at it and go. If you'd rather have it done for you, or want to talk about what the findings mean for your pipeline:

- 📅 [Book a 20-min call](https://koalendar.com/e/meet-with-mickael-jauneau)
- 🔗 [aoris.co/contact-us](https://aoris.co/contact-us/)
