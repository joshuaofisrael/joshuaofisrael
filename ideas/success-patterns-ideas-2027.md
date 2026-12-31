# Success patterns → 2027 ideas

Joshua Israel Ventures LLC · portfolio strategy · Dec 2026

**Scope.** Winners (last ~30 days): mapthemidterms.com, pickyourrow.com, humanoidbeat.com, whichseating.com, whichdrivingtest.com, whichcabin.com (+ spikes: mortarsmash.com, whichchair.com). Losers: broad blogs / general news (pets, macro, B2B SEO, course reviews, general sports).

**Repos inspected.** `midterm-map`, `pickyourrow`, `whichseating`, `whichdrivingtest`, `whichcabin`, `humanoid-news`.

**Out of scope for new ideas.** Outdoor hunting / fishing / campsite booking windows; market backtesting; baggage / lounges / train seat maps; theater seats; cruise ports; national park reservations; sales tax; rocket launches; school calendars. No B2B, client services, or lead-gen. Monetization = AdSense or affiliate only. Regulated niches only if purely educational.

---

## 1. Proven patterns (with repo evidence)

### Verdict table

| # | Hypothesis | Verdict | Evidence |
|---|------------|---------|----------|
| A | Narrow, specific questions | **Confirm** | H1s are decision questions (“Which seats are best at…?”, “Which cabin to book on…?”, “Which Florida road test…”). Every which\* leaf opens with a **Quick answer** box. Losers are topic blogs without a single entity question. |
| B | One structured lookup page per entity | **Confirm** | Entity × template generation across winners (counts below). Hubs index entities; leaves are one URL per entity (or entity × facet). |
| C | Consistent data table on each page | **Confirm** | `table.stats` / `table.facts` / ranked seat tables on which\* and pickyourrow; humanoidbeat deployment tracker is a structured table page. |
| D | Weak SERP competition | **Confirm (intent); soft on repo proof** | Repos encode long-tail URLs (`/venues/{slug}/`, `/florida/road-test/`, `/airlines/{a}/{ac}/seat-map/`). Growth (e.g. pickyourrow Google clicks 82→240) fits low-competition long-tail. Competition itself is not measurable from code—treat as a **selection filter**, not a build artifact. |
| E | Evergreen content | **Confirm (with split)** | which\* + pickyourrow: sourced facts, stable wording, no prices/availability. midterm-map: evergreen civic pages + cycle spike. humanoidbeat: **news cadence** (not evergreen)—separate winning pattern. |
| F | Strong hub ↔ entity internal linking | **Confirm** | Breadcrumbs; league/state/city hubs (seating); line hubs + sister ships (cabin); airline ↔ aircraft ↔ type hubs + RelatedReads/CompareBox (pickyourrow); state picker + topic cross-links (drivingtest); ballot/races/states/results cross-links (midterm). |
| G | Interactive maps & diagrams | **Confirm (refine)** | Strong: original SVG seat maps + overhead (pickyourrow); deck noise maps (whichcabin); US/state maps + ZIP ballot lookup (midterm-map). Light: generic bowl SVG only (whichseating—no inventing section numbers). Absent: whichdrivingtest (picker, not map); humanoidbeat (tracker, not map). **Diagrams win when they answer the page question; generic decoration is optional.** |
| H | Timely spike + evergreen base | **Confirm (midterm-map only)** | Routes: `/ballot/[state]`, `/states/[state]`, `/races/[slug]`, `/results/…`, ZIP tools + maps. Evergreen voter utility carries traffic into / past the spike. |
| I | Niche news beat, low competition | **Confirm (humanoid-news only)** | ~121 article pages, topic hubs (Figure, Unitree, Agility, NVIDIA, China…), deployment tracker, scheduled publish. Not a lookup grid—**narrow beat + sourcing discipline**. |

### Repo snapshot (URL shape → scale)

| Site / repo | Stack | Core entity | Approx. content URLs | URL pattern |
|-------------|-------|-------------|----------------------|-------------|
| pickyourrow | Astro | airline × aircraft config | **56** airlines, **188** configs, **74** guides + best-seats mirrors | `/airlines/{airline}/{aircraft}/seat-map/`, `/best-seats/…`, `/aircraft/{type}/` |
| whichseating | Python → static HTML | venue (+ city/state/league hubs) | **119** venues, **78** cities, **31** states, **6** league pages, **10** guides (~256 HTML) | `/venues/{slug}/`, `/cities/{city-st}/`, `/states/{state}/`, `/leagues/{lg}/` |
| whichdrivingtest | Python → static HTML | state × topic | **~48** state hubs × up to **7** topics (permit, written, road, REAL ID, fees, transfer, teen) + guides → **~360** HTML | `/{state}/`, `/{state}/{topic}/` |
| whichcabin | Python → static HTML | ship (+ line hubs) | **85** ships, **9** line hubs, **8** guides | `/ships/{slug}/`, `/lines/{line}/` |
| midterm-map | Next static export | state / race / district / place | App routes for ballot, states, races, representatives, cities/counties, results, learn; large local geo JSON | `/ballot/[state]`, `/states/[state]`, `/races/[slug]`, `/representatives/…` |
| humanoid-news → humanoidbeat.com | Python `build.py` → `docs/` | article + topic | **~121** news HTML, **10** topic hubs, tracker + standards | `/news/{slug}.html`, `/topics/{slug}.html`, tracker page |

### Shared build DNA (repeatable attributes)

1. **Question H1 + quick answer** before prose.
2. **One template, many entities** from JSON/TS data; omit cells when sources don’t state a number.
3. **At-a-glance fact table** (same columns every leaf).
4. **Original diagram** when it clarifies the decision (seat map, deck noise, bowl, civic map)—never scraped competitor art.
5. **FAQ block + JSON-LD** (`FAQPage` + `Article`/`WebPage` + `BreadcrumbList`) on leaves.
6. **Hub ladder**: index → facet hub (league/line/state/airline) → entity → siblings/peers.
7. **Public/official sources only**; methodology + “not affiliated” footers; legal gate on several repos.
8. **Static hosting** (GitHub Pages); IndexNow/sitemap; AdSense-ready or affiliate CTA where commercial intent is clear (pickyourrow `BookingCTA`).

### Reject / do not copy from losers

- Broad vertical blogs without an entity grid.
- “News about everything” in a crowded category.
- Opinion/explainer sites with no lookup table, no diagram, and no hub graph.
- Invented specifics (section numbers, fees, cabin numbers) when sources are silent—winners **say “not stated”** and still rank.

---

## 2. Suggestions (confirmed patterns only)

### (a) New site ideas (18)

Each idea: entity lookup grid + fact table + hub links; AdSense and/or affiliate; official/public data only.

| # | Working name | Lookup entity | Est. pages | Example query | Why competition is weak | Monetization | Data sources |
|---|--------------|---------------|------------|---------------|-------------------------|--------------|--------------|
| 1 | whichreststop | Interstate rest area / major exit cluster | 800–1,500 | “I-95 rest stops Florida northbound” | State DOT pages are PDFs/maps; few clean per-exit HTML leaves | AdSense; affiliate travel/gas apps | State DOT rest-area lists, FHWA NHS |
| 2 | whichtollplaza | Toll plaza / gantry by road | 400–900 | “Florida Turnpike Boca toll rate” | Official tariff PDFs; weak long-tail HTML | AdSense | State turnpike authorities, FHWA |
| 3 | whichfloodzone | FEMA flood zone by census tract / ZIP centroid (+ address tool later) | 1,000–5,000 | “flood zone for 34236” | FEMA maps exist; consumer “what does AE mean here” pages are thin | AdSense; affiliate flood-prep gear (careful claims) | FEMA NFHL, MSC |
| 4 | whichhardiness | USDA plant hardiness by ZIP | ~40k ZIP or 2–5k city leaves | “planting zone Sarasota ZIP” | Official map; few per-ZIP evergreen explainers with tables | AdSense; affiliate seeds/nurseries | USDA ARS hardiness GIS |
| 5 | whichbroadband | ISP / tech by census block or ZIP | 1,000–10,000 | “fiber providers in 94110” | FCC map is interactive; static per-place SEO pages scarce | AdSense (no lead-gen forms) | FCC National Broadband Map bulk |
| 6 | whichevstall | Charging location × connector / stall layout | 500–2,000 | “CCS stalls at Buc-ee’s Florence KY” | Networks show apps; independent stall-level schematics rare | AdSense; affiliate EV gear / trip planners | AFDC, OpenChargeMap, network status pages |
| 7 | whichairportwalk | Airport × terminal / security checkpoint | 80–150 airports × 3–8 leaves | “walk time T5 Heathrow to gates” | Airline/airport PDFs; few consistent walk-time tables | AdSense; affiliate bags/adapters (not lounge/baggage maps) | Airport operator sites, FAA/CAA diagrams |
| 8 | whichrideheight | Theme park × ride height / transfer rules | 40–80 parks × 20–60 rides | “Universal Orlando height requirements Hagrid” | Park pages bury tables; aggregators thin or outdated | AdSense; affiliate tickets (disclose) | Official park ride pages only |
| 9 | whichrecycling | City / county × material accepted | 400–1,200 | “does Seattle recycle pizza boxes” | Municipal PDFs; material × city long-tail open | AdSense | City sanitation pages, EPA guidance |
| 10 | whichvitalrecord | State × record type (birth/death/marriage) | 50 × 4–6 + how-to hubs | “order Florida birth certificate online” | .gov forms exist; comparison grids across states are rare | AdSense only (no form-filling service) | State vital records .gov |
| 11 | whichclearance | Bridge / tunnel / garage clearance | 1,000–3,000 | “Holland Tunnel height limit” | DOT lists scattered; trucker forums ≠ structured SEO | AdSense; affiliate GPS/truck tools | State DOT overhang lists, Port Authority |
| 12 | whichtide | NOAA tide station | 200–400 | “tide chart Key West today station” | NOAA tools aren’t SEO leaves; local blogs incomplete | AdSense; affiliate fishing/boating *gear* only if non-advice | NOAA CO-OPS stations |
| 13 | whichvacate | Hurricane / wildfire evacuation zone by county tract | 500–2,000 | “Pinellas evacuation zone C map” | County PDFs; few evergreen zone explainers with maps | AdSense | State/county EM GIS, NWS |
| 14 | whichcarseatlaw | State child-passenger law facet pages | ~50 × 4–6 | “New Jersey booster seat age law” | Statute sites dense; plain tables + diagrams scarce | AdSense; affiliate car seats (educational, not medical advice) | State statutes, NHTSA |
| 15 | whichplug | Country / territory power plug & voltage | 200–250 | “what plug in Vietnam 2026” | Crowded but winnable with per-territory tables + adapter diagrams | Affiliate adapters; AdSense | IEC / national standards summaries, embassy pages |
| 16 | whichminimumwage | State + major city wage + tip credit table | 50 + ~100 cities | “minimum wage Seattle 2026 tipped” | DOL summaries lag local pages; city leaves underbuilt | AdSense only | DOL, state labor sites, city ordinances |
| 17 | whichski | Ski area × trail difficulty / lift | 200–400 resorts | “green runs at Alta” | Resort PDFs; independent trail-answer pages uneven | AdSense; affiliate gear/passes | Resort official trail maps (facts only; original diagrams) |
| 18 | whichdistrict | US congressional district by ZIP/address | 435 + state hubs + ZIP tool | “what district is 78701” | Census tools exist; midterm-adjacent evergreen utility under-served as consumer site | AdSense | Census TIGER, House .gov |

### (b) New sections on existing winners

| Site | Extension | Pattern used |
|------|-----------|--------------|
| **pickyourrow** | Aircraft-type comparison hubs with pitch/width tables across airlines; “exit row rules by airline” entity pages; regional carrier expansion | B, C, F, G |
| **whichseating** | Parking-lot / gate-entrance orientation pages per venue; shade seasonality where roofs are open-air and sources allow; college expansion beyond the 15 | A, B, F; light G |
| **whichcabin** | Cabin *category* explainers per ship class (inside/oceanview/balcony/suite) with same noise logic; accessibility cabin notes when lines publish them | A, B, C, G |
| **whichdrivingtest** | Finish MA/IL/CO/NY when quotes verify; CDL knowledge-test overview pages by state (educational); motorcycle endorsement facet | B, C, E, F |
| **mapthemidterms** | Ballot-drop box / early-vote location hubs by county where states publish stable lists; “what’s on my ballot” learn series tied to race entities | B, F, G, H |
| **humanoidbeat** | Expand deployment tracker rows; company dossier leaves (one page per lab) with funding table + source list; weekly “what shipped” digest | C, F, I |

### (c) Portfolio-wide features

| Feature | Amplifies | Rollout note |
|---------|-----------|--------------|
| **Entity compare tool** (side-by-side 2–3 leaves) | B, C, F | Reuse pickyourrow CompareBox; add `?compare=` or `/compare/{a}-vs-{b}/` static pairs for top entities |
| **Calculators** (fee totals, walk-time sums, zone lookup) | A, C | Only with official inputs; show formula + source date |
| **Interactive maps** (ZIP → entity, clickable SVG) | G, H | Midterm ZIP pattern is the template; keep client-side / static |
| **Original diagrams** (stall maps, clearance glyphs, deck/bowl cousins) | G | Same legal rule: original art from public facts; never scrape |
| **Schema pack** | All | Standardize FAQ + Breadcrumb + Article on every leaf; add `Dataset` where tables are primary |
| **Hub completeness score** | F | CI check: every entity links up to hub and sideways to ≥2 siblings |
| **“Not stated” honesty** | Trust / E-E-A-T | Keep omitting invented numbers—winners already do this |

### (d) Top 5 by expected traffic per effort

1. **whichcarseatlaw** — Tiny entity set (~50×5), same state-facet factory as whichdrivingtest, clear parental commercial intent (affiliate seats) plus AdSense. Official statutes are quotable; diagrams (rear-facing / booster) are cheap originals. Fastest path to a full indexable grid.

2. **whichplug** — ~250 territories, one rigid fact table (plug type, voltage, frequency, adapter). Evergreen travel demand, simple SVG plug diagrams, affiliate attach rate. Low research variance once a standards table is locked.

3. **whichreststop** — Large but mechanical pages from DOT lists; map + amenities table per stop; huge road-trip query surface. Effort is ETL + templates, not prose. Weak HTML competitors.

4. **whichrideheight** — Finite parks, obsessive repeat queries before trips, affiliate ticket seasonality. One park template unlocks dozens of ride leaves; official height lines are unambiguous.

5. **whichfloodzone** (ZIP/tract v1) — FEMA bulk data → thousands of leaves + a client-side lookup. Midterm-style map UX already proven in-house. High concern intent; stay educational (no insurance advice). Higher data engineering than #1–2, but page count and query demand justify it.

**Honorable next:** whichbroadband (FCC bulk), whichevstall (diagram moat like seat maps), whichdistrict (midterm synergy).

---

## 3. Selection checklist (use before greenlighting)

- [ ] Can we name the **entity** and the **question** in one H1?
- [ ] Can we ship **≥100** leaves from public/official data without inventing fields?
- [ ] Does every leaf get the **same fact table** columns?
- [ ] Is there a **hub ladder** (index → facet → entity → siblings)?
- [ ] Is SERP dominated by PDFs, tools, or thin blogs—not a strong HTML incumbent?
- [ ] Monetization is **AdSense and/or affiliate** only—no leads, no B2B services?
- [ ] If diagrams help, can we draw **original** ones from public facts?
- [ ] Not on the avoid list above; regulated topics stay **educational**?

---

## 4. Sources for this doc

GitHub (default branch trees + READMEs + sample leaves): `joshuaofisrael/pickyourrow`, `whichseating`, `whichdrivingtest`, `whichcabin`, `midterm-map`, `humanoid-news`. Traffic context from operator notes (Dec 2026), not from analytics exports in-repo.
