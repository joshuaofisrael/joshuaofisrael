# Publishing gate (risk-based checklist)

**Operator:** Joshua Israel Ventures LLC (Florida)  
**Purpose:** Pre-publish / pre-redeploy release gate for portfolio sites. Not legal advice. Missing high-risk proof **fails closed** (hold feature or withhold publish). Low-risk adequate pages may ship without unrelated rewrites.

Use this checklist for every new article, tool, dataset import, image set, product offer, or material site change. Record evidence paths in the site’s `LEGAL_GATE_REPORT.md` / `license-manifest.csv`.

---

## 0. Fail-closed triggers (any = do not publish that feature)

- [ ] Copied dataset, scrape, or large extract **without** written commercial rights evidence on file  
- [ ] Unlicensed photo, logo, footage, or map tiles  
- [ ] Hazardous how-to (structural, electrical, gas, venom, clinical dosing, mounting/load drilling advice, etc.) without qualified review  
- [ ] Personalized paid report / checkout live while licensing or advice-boundary review is open  
- [ ] Child-directed / classroom experience with nonessential tracking or personalized ads still on  
- [ ] Nonessential ads/analytics firing before consent (or after Reject / GPC) in the build under test  
- [ ] Fabricated citation, license, credential, government/brand endorsement, or “confirmed” claim without primary source  

---

## 1. Rights evidence

| Check | Pass criteria | Evidence to attach |
|---|---|---|
| Third-party text/data | Independent facts or licensed source; no TOU-prohibited scrape | `license-manifest.csv` row + terms URL + date checked |
| Images / video | License covers commercial web + any print fulfilment; AI outputs labeled | Manifest + tool terms / stock license |
| Trademarks / logos | No misleading affiliation; nominative fair use documented if used | Screenshot + rationale |
| User uploads | Takedown path ready before enabling UGC | Policy draft + contact monitor |

**Fail closed** if proof is “attribution only,” “fair use assumed,” or “everyone scrapes this.”

---

## 2. Safety & regulated topics

| Topic class | Gate |
|---|---|
| Structural / masonry / load-bearing / hanging hardware | No procedures or load numbers; defer to manufacturer + professional |
| Electrical / gas / appliance repair | No DIY energised steps; official manuals / pros only |
| Animal toxicity / venom / “safe to eat” | Fail closed on unknown; no reassurance from unverified user input; emergency referrals |
| Medical / insurance / Medicare plan choice | General info only; no individualized advice or enrollment leads that conflict with policy |
| Tax deed / title / appraisal | Personalized paid reports held until counsel |
| News involving named people / companies | Announced vs reported vs confirmed; primary source links; correction path |

Qualified reviewer named (engineer, vet, counsel, etc.) or feature stays held.

---

## 3. Primary-source & date checks

- [ ] Claims cite primary/official source URLs (regulator, agency, club, manufacturer, statute handbook)  
- [ ] Figures and deadlines checked against **current** primary page (note retrieved date)  
- [ ] Stale “upcoming” calendar items reconciled or marked past  
- [ ] Secondary blogs/fan accounts not labeled as primary  
- [ ] Correction history updated when changing a prior claim  

---

## 4. AI illustration & AI-drafted copy

- [ ] AI illustrations labeled **in context** (not only a distant policy page)  
- [ ] AI-drafted articles fact-checked against sources; no invented quotes/citations  
- [ ] Model/tool terms allow the commercial use (site + ads + print if applicable)  
- [ ] No claim that AI output is professional advice  

---

## 5. Disclosure, privacy, ads, consent

- [ ] Operator LLC named as contracting party  
- [ ] Privacy and terms match **actual** scripts, cookies, forms, processors  
- [ ] Fresh-profile consent test: US + EEA-like locale/TZ (note geo-IP limits); before interaction / Reject / withdraw / Accept / GPC  
- [ ] Target: no nonessential gtag/ads fetch before Accept or after Reject; equal Accept/Reject; Cookie settings withdraw; strip query strings from analytics `page_location`  
- [ ] Personalized AdSense in EEA/UK/CH only with Google-certified CMP — else NPA only or withhold  
- [ ] Animal / child-audience sites: nonessential tracking & personalized ads disabled until COPPA classification done  
- [ ] Affiliate / sponsored / ads disclosures accurate (“no ads” only if true)  

---

## 6. Consumer / commercial flows

- [ ] Price, product, shipping, returns, and non-waivable rights stated before sale acceptance  
- [ ] Email-acceptance sales (e.g. Moonlit print request) documented; no silent contract formation  
- [ ] No personal guarantees that contradict limited warranties  
- [ ] PII minimized; no sensitive data in form free-text prompts; processors listed  

---

## 7. Accessibility smoke

- [ ] axe/pa11y on home + 2 key pages; fix critical/serious  
- [ ] Keyboard reachability of consent controls and primary CTA  
- [ ] Meaningful labels on forms/tools  

Automation ≠ WCAG conformance claim.

---

## 8. Sign-off

| Role | Name | Date | Result |
|---|---|---|---|
| Editor / operator | _TBD_ | | Pass / Hold |
| Qualified reviewer (if required) | _TBD_ | | Pass / Hold |
| Counsel (if required) | _TBD_ | | Pass / Hold |

**Publish only if Section 0 is clear and required rows above Pass.** Deployment remains owner-approved.
