# Example 1 — Rodicar

**Site:** [rodicar.es](https://rodicar.es) — a Spanish industrial supplier of lubrication, fluid-handling, and workshop equipment.

**Scale:** ~250 pages across products, solutions landing pages, and project case studies.

**What the mapper found:** the headline below.

---

## The headline finding

**Anticongelante (antifreeze) — a full product line — has zero product pages on the site.**

The taxonomy (built from the client's catalogue and confirmed by the page inventory) lists **nine** parts lines:

```
P-LUB  Lubricante          44 product pages
P-GRA  Grasa               36 product pages
P-URE  Urea                24 product pages
P-EST  Estructuras          20 product pages
P-CONT Anticontaminación   11 product pages
P-CAR  Carburante          10 product pages
P-AIR  Aire y Fluido        10 product pages
P-CTRL Control de Fluidos    4 product pages
P-ANT  Anticongelante        0 product pages   ← the gap
```

Anticongelante is **absent from the navigation, absent from the product catalogue on the site, and absent from search.** Yet it appears inside project case studies — Rodicar **does** install antifreeze systems for industrial clients. They sell the capability. The site does not surface it.

**This is invisible to nav-based audits.** It is invisible to anyone browsing the site like a buyer would. It is only detectable by pulling all three sitemaps and cross-checking the URL inventory against the catalogue line-list.

In B2B terms, that is a line of business with no web presence — buyers researching antifreeze dispensers find nothing and go to a competitor. **It's lost pipeline, not a content gap.**

---

## Other findings the same run surfaced

- **Two "orphan" pages reclassified as line magnets.** A blog post about AdBlue regulation and a page about used-oil-disposal fines look like SEO content — but each pulls a reader toward a specific line (Urea and Anticontaminación respectively). The mapper caught them as evidence for those lines, not as orphans to discard.
- **A capability with no line.** A `/mecanizados/` (CNC machining) page exists and is real — but no line in the catalogue covers it. Either a missing line, or a deliberately-unsold service. Raised for human decision.
- **Site-hygiene clutter.** ~15 dead URLs: 2015-era demo pages, COVID-era gel-dispenser pages, multiple test pages. Excluded from the map, reported as a remediation finding.
- **Line co-occurrence in projects.** ~25 of 30 portfolio case studies are S-INST (custom installations) that bundle three to five product lines together — evidence that installations are Rodicar's dominant sales motion, and useful real-world data for any downstream interest-weighting work.

---

## The full map

The complete inventory pull, classification, and findings are in [`full-map.md`](./full-map.md) — 159 products, ~60 pages, 30 projects, all classified.

---

## Why this example matters

This is what the mapper is for. A clean menu sat over a messy site. A buyer saw nine product lines. A senior employee at Rodicar, asked the same question, would have said nine. The reality is the taxonomy has ten lines and one of them is invisible.

The mapper doesn't know about Rodicar's business. It pulled the catalogue, pulled the sitemap, classified mechanically, and the gap was the result. That's the value: a structured method that catches what familiarity hides.
