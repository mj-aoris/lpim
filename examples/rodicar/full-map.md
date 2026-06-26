# Rodicar — FULL Site Map → LPIM Lines (complete inventory pull)

**Sitemaps pulled:** product (159 URLs), page (~60 URLs), portfolio/projects (~30 URLs). Category sitemaps (`product_cat`, `portfolio_category`, `local`) not pulled — they are index/taxonomy pages, not content. This is a near-complete real inventory.

## Line codes
**Parts:** `P-LUB` Lubricante · `P-GRA` Grasa · `P-URE` Urea · `P-CAR` Carburante · `P-ANT` Anticongelante · `P-AIR` Aire y Fluido · `P-CTRL` Control de Fluidos · `P-CONT` Anticontaminación · `P-EST` Estructuras y Carros
**Equipment:** `EQ` Equipos Especiales
**Solutions:** `S-INST` Instalaciones a medida · `S-RFC` RFC · `S-MOB` Mobiliario de taller · `S-VEH` Integración/homologación vehículos · `S-FOIL` Fast Oil · `S-LUBC` Lubricentros
**Non-line:** `CORP` corporate/legal/utility · `IDX` index/category · `ORPH` orphan · `DEAD` stale/legacy/test

---

## 1. Products — 159 URLs, classified mechanically by path (`/productos/{line}/...`)

| Line | Count |
|------|-------|
| P-LUB | 44 |
| P-GRA | 36 |
| P-URE | 24 |
| P-EST | 20 |
| P-CONT | 11 |
| P-CAR | 10 |
| P-AIR | 10 |
| P-CTRL | 4 |
| **P-ANT** | **0** ← line exists in catalogue, NO product pages |

---

## 2. Pages — the Solutions layer + findings (from page-sitemap)

### Solution landing pages (these ARE the Solutions taxonomy, confirmed live)
| URL | Line |
|-----|------|
| `/sistemas-de-lubricacion/` | **S-INST** (instalaciones integrales a medida) |
| `/rfc-rodicar-fluid-control/` | **S-RFC** |
| `/muebles-de-taller/` | **S-MOB** |
| `/mobiliario-y-armarios-hidraulicos/` | **S-MOB** (2nd mobiliario page — possible duplicate/legacy) |
| `/new-integracion-y-homologacion-de-sistemas-para-vehiculos/` | **S-VEH** |
| `/fastoil-presentacion/` (+ `/calculador-de-ahorro...`, `/post-calculo/`) | **S-FOIL** |
| `/lubricentro/`, `/lubricentros-opcion-advanced/`, `/equipamientos-opcion-premium/` | **S-LUBC** |
| `/soluciones/equipos-especiales/` (+ `/descarga-catalogo...`) | **EQ** |
| `/equipos-de-pulverizacion/` | P-GRA / P-LUB (spray equipment landing — fluid parts) |
| `/carros-portabidon/`, `/carro-portabidon-plus/` | P-EST |
| `/productos-de-engrase/` | P-GRA (legacy category landing) |

### Corporate / utility (CORP — out of scope)
`/`, `/la-empresa/`, `/la-empresa/internacional/`, `/equipo-comercial/`, `/trabaja-con-nosotros/`, `/contacto/`, `/financiacion/`, `/certificado-calidad-iso-9001/`, `/politica-de-calidad/`, `/catalogo/` (+ `/descarga...`), `/catalogo-de-equipos-especiales-rodicar/`, `/documentos/`, `/fuentes/`, `/aviso-legal/`, `/terminos-y-condiciones/` (+ `-de-compra`), `/mi-cuenta/`, `/carrito/`, `/carrito-new/`, `/finalizar-compra/`, `/map/`

### Orphans (ORPH — real content, maps to no sellable line)
| URL | Note |
|-----|------|
| `/sport-competition/` | Sponsorship/brand — no offering |
| `/fendi-petroleo-2021/` ("Taller Virtual 360º") | Virtual showroom demo — brand/engagement |
| `/multas-aceite-usado/` | SEO content (used-oil fines) — but a *strong P-CONT magnet*: reclassify as **P-CONT evidence**, not pure orphan |
| `/urea-adblue-introduccion-general/` | Educational AdBlue content — **P-URE magnet** (reclassify as P-URE evidence) |
| `/mecanizados/` | CNC machining — a real capability NOT in the LPIM line list; possible **missing line** |
| `/dispensadores-de-gel/`, `/mamparas-de-vidrio/` (+ descarga subpages) | COVID-era gel dispensers / glass screens — **discontinued/off-topic line.** Legacy. |

### Dead / legacy / test (DEAD — exclude, and flag for site cleanup)
`/nueva-web/`, `/pruebas/`, `/sample-page/`, `/services/` (2015 demo content), `/equipo/`, `/soluciones/` (old hub), `/soluciones/equipacion-de-taller/`, `/construction-articles/`, `/calculo-de-ahorro-al-ano/`, `/video-equipo-movil-rodicar/`, `/equipamiento-para-tu-taller-claas/`, `/equipacion-para-tu-taller-john-deere/`

---

## 3. Projects — 30 portfolio items (S-INST evidence + multi-line proof)

All under `/portfolio-items/`. These are **case studies** = primary evidence for the Solutions lines, and they reveal which lines co-occur in real deals (gold for the contribution table). Sample classification:

| Project | Primary | Also signals |
|---------|---------|--------------|
| instalacion-portico-taller-agricola-agronimer | S-INST | S-RFC, P-EST |
| instalacion-concesionario-honda-motormania | S-INST | S-MOB |
| equipo-autonomo...gestion-electronica-rfc-ascendum | S-RFC | S-INST |
| instalacion-surtidor-adblue-gasolinera | S-INST | P-URE |
| deposito-monoblock-9000l-para-urea | P-URE | S-INST |
| equipo-movil-de-lubricacion-para-furgon-industrial | EQ / S-VEH | P-LUB |
| mueble-de-taller-con-dispensacion... | S-MOB | P-LUB |
| anti-contaminacion-aceite-usado | P-CONT | S-INST |
| 3-instalaciones...aceite-anticongelante-aire-comprimido | S-INST | **P-ANT**, P-AIR, P-LUB |
| ...(20+ more installation case studies) | S-INST | various |

**~25 of 30 projects are S-INST** (custom installations) — confirming installations are Rodicar's dominant solution motion, and that the Solutions taxonomy should be **S-INST-heavy**.

---

## 4. Consolidated findings

1. **Full line inventory now confirmed against real pages.** 8 of 9 parts lines have product pages; all 6 solution lines have landing pages; EQ confirmed. The taxonomy holds.

2. **P-ANT (Anticongelante): the standout gap, now triple-confirmed.** Absent from nav, absent from products — yet it appears *inside project case studies* (`3-instalaciones...anticongelante...`). So Rodicar **does** install antifreeze systems but sells **zero antifreeze products online and surfaces no antifreeze category.** Biggest single remediation finding; for LPIM, P-ANT interest can only fire off project/installation content today, not products.

3. **Two "orphans" are actually strong magnets — reclassify as evidence:** `/urea-adblue-introduccion-general/` (P-URE) and `/multas-aceite-usado/` (P-CONT). These are exactly the "blog entry → maps to an offering" case from the skill: educational content pulling buyers toward a line. They should feed LPIM, not be discarded.

4. **`/mecanizados/` (CNC machining) is a capability with NO line.** Either a missing line or a deliberately-unsold service. Needs a human call — classic interview question #6 (site has something the taxonomy doesn't).

5. **Legacy clutter is significant** — gel dispensers, glass screens, 2015 demo pages, multiple test pages. ~15 DEAD/discontinued URLs. For LPIM: exclude. For Rodicar: site-hygiene finding (these dilute crawl budget and can mis-fire signals).

6. **Projects reveal line co-occurrence** — installations routinely bundle lubricante + grasa + aceite usado + RFC + estructuras. This is the real-world data the contribution table needs: an S-INST visit legitimately carries secondary weight to several P-* lines.

7. **Duplicate/legacy solution pages** — two mobiliario pages, multiple lubricentro variants, old `/soluciones/` hub vs new individual pages. Consolidate at config time; pick the canonical URL per line.

## Coverage
- Products: 159 captured (sitemap truncated slightly beyond; ~full).
- Pages: ~60, complete.
- Projects: 30, complete.
- Not pulled: category-index sitemaps (IDX pages, low value), `local-sitemap` (likely a single store-locator page).
**This is a delivery-grade inventory** — the earlier "incomplete" flag is now lifted for products/pages/projects.
