# Moonlit Windows — proposed legal-gate patches

**Live domain:** https://moonlitwindows.com  
**Source repo (discovered):** `joshuaofisrael/promptframed` (CNAME = `moonlitwindows.com`)  
**Coordinator note:** Live Cloudflare/GitHub Pages content is **ahead of** parts of `promptframed` (guides under `/guides/`, including hanging-heavy-frames; order-request / no on-site payments wording). Apply these patches to the live tree and port into `promptframed` (or the Pages source of truth) before deploy.

## Files in this folder

| File | Purpose |
|---|---|
| `hanging-heavy-frames.replacement.html` | P0 safety rewrite of the hanging guide body (defer to hardware ratings + professional installer) |
| `consent-gate.snippet.html` | Conservative consent gate: no gtag/AdSense fetch until Accept; Reject/GPC = denied |
| `privacy.replacement-sections.md` | Privacy/ad policy text that matches gated behavior |
| `terms-print-flow.replacement-sections.md` | Print-request / sale, mural, shipping, returns, PII, no personal guarantees |
| `image-policy.ai-label.snippet.md` | Clearer in-context AI illustration labeling |
| `PATCH_NOTES.md` | Evidence summary and apply order |

IDs observed live (do not remove; gate only): GA4 `G-663R8VD62L`, AdSense `ca-pub-5681559774142917`, ads.txt publisher line intact.
