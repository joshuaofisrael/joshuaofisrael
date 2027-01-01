# RankFootprint — proposed legal-gate patches

**Live domain:** https://rankfootprint.com  
**Source repo (discovered):** `joshuaofisrael/maps-rank-tracker` (CNAME = `rankfootprint.com`)  
**Coordinator note:** Repo README still describes paid grid-scan / Stripe / SerpApi product pages (`pricing.html`, `free-scan.html`, `/app/`). Live marketing home emphasizes **free guides and browser tools**. Reconcile product claims before any paid feature leaves hold. Consent/privacy patches apply either way.

## Files

| File | Purpose |
|---|---|
| `consent-gate.snippet.html` | Gate GA4 `G-ZB0BKNS2XN`; no ads tags observed live (policy says future AdSense) |
| `privacy.replacement-sections.md` | Match gated analytics; fix “future ads” vs actual script loading |
| `a11y-notes.md` | axe results + landmark fixes |
| `PATCH_NOTES.md` | Evidence |

Do not invent a certified CMP. If AdSense is enabled later, require consent + certified CMP for EEA/UK/CH personalized ads.
