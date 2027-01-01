# LEGAL_GATE_REPORT — portfolio coordinator (moonlitwindows.com + rankfootprint.com)

**Branch:** `legal-gate-2027-01`  
**Repo:** joshuaofisrael/joshuaofisrael (portfolio)  
**Date:** 2027-01-01  
**Scope:** LIVE audits + proposed patches under `legal-gate/`; no merge, no deploy, no external contact.  
**Caveats:** EEA tests used `de-DE` + `Europe/Berlin` only — **real geo-IP not simulated**. This is not a compliance certification or “zero risk” claim.

## Issue table

| domain | exact URL | observed issue | priority | current evidence | fix made | test results | unresolved / owner |
|---|---|---|---|---|---|---|---|
| moonlitwindows.com | https://moonlitwindows.com/ | No consent UI; GA4+AdSense+doubleclick+CF insights load on first visit (US, EEA-like, GPC) | P0 | `_evidence/consent/moonlitwindows_*.json`; head scripts `G-663R8VD62L`, `ca-pub-5681559774142917` | Proposed `legal-gate/moonlitwindows/consent-gate.snippet.html` | Playwright: ≥12 nonessential reqs before interaction; Reject/Accept controls absent | Implement in `promptframed` + certified CMP question → Joshua |
| moonlitwindows.com | https://moonlitwindows.com/privacy | Policy claims GA/AdSense opt-out via browser/add-on/Ads Settings; implies legitimate interest; does not match unconditional tag load | P0 | Live privacy quotes opt-out add-on; network still loads gtag/adsbygoogle | `privacy.replacement-sections.md` | Text vs network compared | Counsel review of lawful basis framing → counsel |
| moonlitwindows.com | https://moonlitwindows.com/guides/hanging-heavy-frames/ | Operational drilling/load advice (stud bite, anchors/toggles, plaster/brick drilling, lb thresholds) | P0 | `_evidence/moonlitwindows/hanging-heavy-frames.txt` | `hanging-heavy-frames.replacement.html` (defer to manufacturer + pro) | Content review only | Port live-only guide into source repo → Joshua/editor |
| moonlitwindows.com | piece pages + `/order/` | FormSubmit sale path: product accuracy, mural “removes cleanly”, shipping estimates, print-partner rights proof, PII to personal Gmail | P0–P1 | Form action `formsubmit.co/joshuaofisrael@gmail.com`; terms §1–5 live; piece mural claims | `terms-print-flow.replacement-sections.md` | No form submitted (house rule) | Print-partner & AI-tool commercial terms evidence → Joshua/counsel |
| moonlitwindows.com | https://moonlitwindows.com/image-policy/ | AI illustrations; Source link only; explicitly no on-image AI badge | P1 | image-policy live text | `image-policy.ai-label.snippet.md` | — | Confirm ad-network labeling expectations → Joshua |
| moonlitwindows.com | home, guide, piece, privacy | axe: moderate `landmark-one-main`, `region` | P1 | `_evidence/a11y/*.json` | Noted; consent snippet uses dialog semantics | axe-core 4.10.2 | Manual a11y after CMP → Joshua |
| moonlitwindows.com | repo mapping | Assumed no repo; actually `promptframed` | monitor | CNAME + README | Documented in `domain-inventory.md` | clone verified | Keep dual-repo process clear → Joshua |
| moonlitwindows.com | `promptframed` vs live | Live order-request / guides ahead of repo (repo footers still show $35/$69 checkout-era copy) | P1 | repo `privacy.html`/`terms.html` vs live | Noted live-only; patches target live | diff sampled | Port + delete stale price claims → Joshua |
| rankfootprint.com | https://rankfootprint.com/ | No consent UI; GA4 `G-ZB0BKNS2XN` + CF insights on first load; GPC ignored | P0 | `_evidence/consent/rankfootprint_*.json` | `legal-gate/rankfootprint/consent-gate.snippet.html` | 5 nonessential reqs first load; no AdSense hosts | Implement in `maps-rank-tracker` → Joshua |
| rankfootprint.com | https://rankfootprint.com/privacy | Discloses GA; says ads not loaded yet (matches network); opt-out add-on ≠ prior consent | P0 | privacy.txt + consent JSON | `privacy.replacement-sections.md` | AdSense absent confirmed | Counsel → counsel |
| rankfootprint.com | `/pricing.html`, `/free-scan.html`, `/app/` in repo | Paid scan / Stripe / SerpApi product still in repo while home markets free tools | P1 | maps-rank-tracker README + files | Hold note only (no payments enabled) | URLs exist in repo | Confirm hold + SerpApi rights → Joshua/counsel |
| rankfootprint.com | home | axe moderate `region` | P1 | a11y summary | `a11y-notes.md` | axe run | Wrap `<main>` → Joshua |
| portfolio | n/a | Extra repos/domains vs 44-list naming | monitor | `legal-gate/domain-inventory.md` | Inventory written | probes + CNAME map | Joshua confirms slot 44 + orphans |
| moonlitwindows.com | legal pages | Privacy, Terms, Contact, About, Image policy present; ads.txt present | no finding | HTTP 200 probes | — | — | — |
| rankfootprint.com | legal pages | Privacy, Terms, Disclaimer, Editorial, Image policy, Contact present | no finding | sitemap + fetches | — | — | — |
| rankfootprint.com | tools copy | “Tools run in your browser / nothing uploaded” consistent with localStorage checklist claim | no finding (monitor) | home + privacy | — | not a formal security audit | Re-verify if Worker endpoints go live → Joshua |

## Tests run

1. **LIVE Playwright consent** — `_evidence/consent_test.mjs` → `_evidence/consent/*.json` (US, EEA-like, GPC) for both domains.  
2. **axe-core** — home + 2–3 key pages each → `_evidence/a11y/`.  
3. **Link/legal page probes** — privacy/terms/contact/about/ads.txt/sitemaps.  
4. **No local site build** in this portfolio repo (no site source); patches are reviewable proposals.  
5. **No FormSubmit sends, purchases, or deployments.**

## Unverified

- Real EEA geo-IP ad behavior / Funding Choices.  
- Print partner contract and generative-image license files (not in public site).  
- Whether nightwindows.com / nightshadeart.com are operator-controlled.  
- Full crt.sh coverage (429s).  
- Contents of TaxDeedPack deliverables (out of coordinator site scope beyond portfolio template).
