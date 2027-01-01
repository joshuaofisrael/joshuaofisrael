# Moonlit Windows patch notes (LIVE audit 2027-01-01)

## Consent / tracking (P0)

Playwright fresh profiles against https://moonlitwindows.com/ :

| Context | Banner / Accept / Reject | Nonessential before interaction | Cookies set on first load |
|---|---|---|---|
| US (en-US, America/New_York) | None | gtag, AdSense, doubleclick, GA collect, Cloudflare insights | `_ga`, `_ga_663R8VD62L`; often `test_cookie` on `.doubleclick.net` |
| EEA-like (de-DE, Europe/Berlin) — locale/TZ only; **real geo-IP not simulated** | None | Same hosts | Same GA cookies |
| US + `Sec-GPC: 1` | None / GPC ignored | Same hosts | Same |

Policy claims browser/add-on opt-out for GA and Ads Settings opt-out for personalized ads, but scripts load **unconditionally** with no Consent Mode v2 defaults denied and no CMP. That is the mismatch to fix.

## Hanging guide (P0 harm)

LIVE URL: https://moonlitwindows.com/guides/hanging-heavy-frames/  
**Live-only** relative to `promptframed` checkout on 2027-01-01 (no `/guides/hanging-heavy-frames/` in that clone).  
Gives specific drilling/load advice (stud bite depth, 15 lb thresholds, toggle/anchor choices, plaster/brick drilling). Replace with deferred text in `hanging-heavy-frames.replacement.html`.

## Print request / sale (P0–P1)

- FormSubmit POST to `joshuaofisrael@gmail.com` on piece pages and `/order/` (name, email, piece, size, message). No payment on site; email acceptance creates the sale (terms §1 live).
- Product claims: poster/framed 12×18; mural 4×6 ft peel-and-stick; “removes cleanly from most smooth painted walls”; mural ships 1–2 weeks (piece page).
- Print partner named only generically; no written commercial print-license evidence in public pages.
- Returns: damaged/misprint within 30 days; non-waivable rights acknowledged once.
- Image policy: AI illustrations credited via “Source” link only — **no on-image AI label**.

## Accessibility (axe-core)

Home, hanging guide, sample piece, privacy: moderate `landmark-one-main` and `region`. No critical axe hits in automated pass; manual keyboard/consent UI still needed after CMP is added.

## Apply order

1. Hold/replace hanging guide content (safety).
2. Add consent gate; remove unconditional gtag/adsbygoogle from `<head>`.
3. Align privacy + terms + image-policy text.
4. Re-run consent test + axe on home, hanging guide, piece page.
5. Port into `promptframed` (and any live-only generator) — do not deploy until owner approval.
