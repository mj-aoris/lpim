# Output templates

The skill produces **two separate outputs**, by design — they serve different readers and different moments:

- **Output A — Findings Brief** (the pitch): short, stranger-facing, leads with what's wrong/valuable. The artifact that earns a conversation.
- **Output B — Product Interest Map** (the deliverable): comprehensive, the full taxonomy + page map + config. The work product.

**One spine, not two disconnected docs.** Every claim in the Brief (A) must be traceable to the evidence in the Map (B). The Brief is the readable surface of a rigorous map underneath — its credibility comes from B existing. Never ship A as floating assertions.

There is still ONE hard stop: the **Phase 2 review artifact** (below) comes first and must be confirmed before either A or B is produced.

Keep these structures. Translate prose into the user's language, but keep **line names verbatim** and the **config block untranslated**.

---

## Phase 2 — Review artifact (the hard stop — present, then STOP)

This is a draft for confirmation, not a deliverable. Present it, invite edits, and do not produce A or B until the user confirms.

```markdown
# Product Interest Map — DRAFT for review
**Company:** [name]   **Market / site scope:** [which market(s) — e.g. US site only / all regions as one / per-market]
**Site(s):** [domains]   **Scan mode:** [I fetched live / sitemap-only / you supplied content]
**Taxonomy source:** [client-supplied skeleton + site / inferred from site only]

## Proposed product lines
For each line:
- **[Line name — verbatim]** — [one-line definition]. Source: [client-supplied / inferred]. Supporting pages: [count].

> Lines marked **inferred** were not in the client's list — confirm they're real, or dismiss them.

## Page → line associations
| Page | Line | Confidence | Why |
|------|------|-----------|-----|
| /path | [Line name] | high/med/low | [one clause] |
...

## Needs your eye
**Pages that map to no line:**
| Page | Bucket | Note |
|------|--------|------|
| /path | magnet / orphan / IDX / CORP / DEAD | [why — and for magnets, which line it points to] |

**Low-confidence assignments:** [the rows most likely to be wrong]
**Coverage gaps:** [pages/sections not read and why; lines with few/zero supporting pages; ambiguous overlaps]

## Your move
Confirm or change: rename lines · reassign pages · split/merge lines · confirm or drop inferred lines · resolve the no-line pages · resolve any market-scope or grouping question. I'll apply changes and re-show, then produce the Findings Brief + the full Map.
```

Apply edits and re-present if changes are substantial. Proceed only on explicit confirmation.

---

## Output A — Findings Brief (the pitch)

Short. Stranger-facing. **Leads with the most valuable finding.** Written so a decision-maker who doesn't care how it works gets the point in 60 seconds. Each finding: one line of *what*, one line of *why it matters*, and a pointer into the Map (B) for the evidence. Frame in business terms (lost pipeline, competitor capture), not mechanics.

```markdown
# What we found on [Company]'s site
*A [product interest map] of [domain(s)] · [market scope] · [date]*

## Headline findings
Lead with the 1–3 that matter most. Typical highest-value findings:

1. **[Hidden line — the money shot].** [Offering] is a real part of the business but has **no/almost no web presence** — a buyer researching it finds nothing and goes to a competitor. *Lost pipeline.* → see Map §[x].
2. **[Mis-/under-served line].** [Offering] is buried / only reachable by search / scattered across N inconsistent pages. → see Map §[x].
3. **[Site-hygiene drag].** N dead/legacy pages (discontinued lines, old campaigns) still live, diluting the site and mis-signalling. → see Map §[x].

## What the site covers (at a glance)
[N] product lines identified, [N] pages mapped. One-line shape of the taxonomy — e.g. "9 catalogue lines + 1 equipment line + 6 solution lines." Full breakdown in the Map.

## The one thing to do next
[The single highest-leverage action — usually: surface the hidden line. Stated plainly.]

*Full taxonomy, page-by-page map, and the data export are in the accompanying Product Interest Map.*
```

The Brief never invents findings to seem impressive. If the cleanest finding is "the site is actually well-structured," say that — an honest "you're in good shape, here's the map" still demonstrates the work.

---

## Output B — Product Interest Map (the deliverable)

Comprehensive. The work product the operator/client keeps and builds on.

```markdown
# Product Interest Map — [Company]
*Generated [date] · Market scope: [scope] · Language: [lang] · Status: reviewed & confirmed*

## 1. Taxonomy
| Line (verbatim) | Definition | Source | Pages |
|-----------------|-----------|--------|-------|
| [name] | [def] | client / inferred-confirmed | n |

## 2. Page → line map
| Page | Line | Confidence | Why |
|------|------|-----------|-----|
| /path | [name] | high/med/low | [clause] |

## 3. Diagnostics (the evidence behind the Brief)
**Hidden lines (in materials, ~0 pages):** [table — line, page count, where it does/doesn't appear] — the lost-pipeline findings.
**Pages mapping to no line, by bucket:**
| Page | Bucket | Note |
|------|--------|------|
| /path | magnet → [line] / orphan / IDX / CORP / DEAD | [why] |
**Low-confidence assignments:** [list]
**Capabilities with no line:** [anything the site shows that fits no line — missing line or unsold service]

## 4. Coverage & quality report
- Scan mode and what it limited (incl. any blocked/unread pages and why).
- Market scope and which domains were enumerated.
- Site legibility: does the site express its offerings clearly enough to classify reliably? Where not, say so.
- Confidence summary: how much of this map is solid vs needs client input.

## 5. Data export
The machine-readable config block (below) — import to spreadsheet / CRM / downstream system.
```

---

## The config block (lives in Output B, §7)

A fenced JSON block: the structured version of the map. **English keys. Client line names as values. Never translated.**

```json
{
  "company": "[name]",
  "market_scope": "[which market(s) this map covers]",
  "site_domains": ["..."],
  "generated": "[date]",
  "status": "reviewed",
  "product_lines": [
    {
      "name": "[client line name — verbatim]",
      "definition": "[short]",
      "source": "client | inferred_confirmed",
      "pages": [
        { "url": "/path", "confidence": "high|medium|low", "reason": "[clause]" }
      ]
    }
  ],
  "no_line_pages": [
    { "url": "/path", "bucket": "magnet|orphan|idx|corp|dead", "maps_to": "[line if magnet, else null]", "note": "[why]" }
  ],
  "hidden_lines": [
    { "name": "[line]", "page_count": 0, "note": "in materials, absent from site — lost pipeline" }
  ],
  "coverage": {
    "scan_mode": "live_fetch | sitemap_only | user_supplied",
    "market_scope": "[scope]",
    "pages_unread": ["..."],
    "site_legibility": "good | partial | poor",
    "notes": "[...]"
  }
}
```

Keep keys exactly as shown so anything consuming the block can rely on them.
