# RankFootprint patch notes (LIVE audit 2027-01-01)

## Consent / tracking (P0)

Playwright fresh profiles against https://rankfootprint.com/ :

| Context | Banner | Nonessential on first load | Cookies |
|---|---|---|---|
| US | None | googletagmanager, google-analytics collect, Cloudflare insights | `_ga`, `_ga_ZB0BKNS2XN` |
| EEA-like (locale/TZ only; geo-IP not simulated) | None | Same | Same |
| US + Sec-GPC: 1 | GPC ignored | Same | Same |

Privacy policy discloses GA4 and claims ads are not loaded until enabled. **Network confirms no AdSense hosts** on first load; GA4 **does** load immediately — opt-out add-on language does not equal prior consent. Gate GA4.

## Legal pages checked

`/privacy`, `/terms`, `/disclaimer`, `/editorial/`, `/image-policy/`, `/contact/` — present; LLC named. Tools claim local-only checklist storage — consistent with “localStorage on device” disclosure; still minimize any future server endpoints.

## Accessibility (axe-core)

| URL | Violations |
|---|---|
| `/` | moderate `region` |
| `/privacy` | none (automated) |
| `/tools/gbp-optimization-checklist` | none (automated) |

## Product drift

Repo includes `pricing.html` / `$1` sample scan schema.org offers; confirm whether those URLs are linked from live nav. If reachable, hold paid scans until counsel reviews (payments, SerpApi data terms, accuracy claims). Coordinator does not enable payments in this sprint.
