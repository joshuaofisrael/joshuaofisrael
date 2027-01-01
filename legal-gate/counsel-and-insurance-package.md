# Limited-scope counsel & insurance package (template)

**Not legal advice.** Template for a low-cost, limited-scope consultation with a business attorney (Florida-aware) and an insurance broker. Placeholders (`{{…}}`) are for per-site findings from the legal-gate sprint.

---

## 1. Operator

| Field | Value |
|---|---|
| Legal name | Joshua Israel Ventures LLC |
| Jurisdiction | Florida, USA |
| Trade names / DBAs observed | Moonlit Windows, Night Windows, Night Shade Art, Prompt Framed, RankFootprint, Mortar Smash, and other site brands listed below |
| Primary contact | {{OPERATOR_EMAIL}} |
| Engagement ask | Limited review of open portfolio questions below; written issue list + priority order; **no** request for full compliance certification |

---

## 2. Domains by category (44-slot inventory)

> Brief refers to a **44-domain** portfolio. Coordinator reconstructed the inventory below from the owner brief, public GitHub repos under `joshuaofisrael`, live HTTP probes, and selected crt.sh lookups (2027-01-01). Confirm with Joshua if any slot is wrong.

### News / media / commentary
1. aiheadlinehub.com  
2. fiscalhour.com  
3. ringzine.com  
4. decidefootball.com  
5. gridandpit.com  
6. photondispatch.com  
7. humanoidbeat.com  
8. evnewsdesk.com  
9. trendsincoming.com  

### Data / maps / sports references
10. coastermap.com  
11. whichcabin.com  
12. whichseating.com  
13. lineupconfirmed.com  
14. mapthemidterms.com  
15. mapthegeneral.com  

### Consumer evergreen / tools
16. whicherrorcode.com  
17. smarttirepicks.com  
18. getgaragedoorquote.com  
19. whichflbeach.com  
20. whichcarfit.com  
21. whichdrivingtest.com  
22. whichseniorplan.com  
23. whichfrost.com  
24. whichinkfits.com  
25. lastcallfurnishings.com  
26. viewingready.com  
27. pickyourrow.com  
28. noravellestays.com  
29. restockrally.com  

### Animals / education (COPPA-sensitive classroom/games risk)
30. snakewise.org  
31. snoutswise.com  
32. meowwise.com  
33. bigcatwise.com  
34. pandaswise.com  
35. tuskwise.com  
36. highermathguide.com  
37. simplemacroguide.com  

### Commerce / reports / local SEO
38. moonlitwindows.com (print requests)  
39. taxdeedpack.com ($149 personalized reports — hold)  
40. rankfootprint.com (guides/tools; paid scan pages in repo)  
41. namedscan.com  
42. coursegauge.com  
43. mortarsmash.com (brickworks repo)  

### Slot 44 / edge
44. {{CONFIRM: abandonedoilwells.com stub **or** market-backtest.pages.dev **or** other owner-designated domain}}

### Active extras / naming discrepancies (not necessarily in the 44)
See `legal-gate/domain-inventory.md`.

---

## 3. AI activities (portfolio-wide)

| Activity | Where (examples) | Notes for counsel |
|---|---|---|
| AI-drafted articles | News desks, evergreen guides | Source discipline; defamation; disclosures |
| AI illustrations | Moonlit / Night Windows; other image policies | Training-data / tool ToS; commercial print rights; labeling |
| Automated news pipelines | ai-news, humanoid, EV, fiscal, sports | Live may be ahead of repo; correction workflows |
| Calculators / browser tools | RankFootprint checklists; animal estimators; fitment tools | Output liability; “not advice” boundaries |
| Outreach email | {{CONFIRM channels}} | CAN-SPAM; suppression — **do not send during sprint** |

---

## 4. Revenue types

| Type | Status / notes |
|---|---|
| Google AdSense | Live on multiple sites (e.g. Moonlit `ca-pub-5681559774142917`); consent gaps common |
| Affiliates | {{PER_SITE}} |
| TaxDeedPack $149 personalized reports | **Paused / hold** pending counsel |
| Moonlit Windows print requests | FormSubmit → email acceptance creates sale; no on-site checkout |
| RankFootprint paid scans | Described in repo; confirm live hold |
| NamedScan / other paid reports | {{PER_SITE}} |
| Outreach email monetization | {{PER_SITE}} — no sends this sprint |

---

## 5. Open legal questions (by theme)

### A. IP and data licensing
- Commercial rights for third-party databases (RCDB, CruiseMapper, F1, Daily Faceoff, Wikipedia lists, patent datasets, AP/RTVE election data, SerpApi Maps results, etc.).  
- AI image tool terms vs paid print fulfilment (Moonlit).  
- Print-partner authorization scope.  
- {{SITE_FINDINGS_IP}}

### B. Product liability and hazardous advice
- Hanging/load/drilling guides (Moonlit P0); garage door, tire plug/patch, error-code electrical/gas, brick footing/mix, mounting-load furniture, venomous labeling, pet toxin estimators.  
- Standard: fail closed + professional/manufacturer referral.  
- {{SITE_FINDINGS_SAFETY}}

### C. Privacy, cookies, ads consent
- Unconditional GA4/AdSense before consent (Moonlit, RankFootprint audited).  
- GPC ignored; no equal Reject; policy vs network mismatch.  
- Certified CMP for EEA/UK/CH personalized ads.  
- {{SITE_FINDINGS_PRIVACY}}

### D. COPPA / child-directed portions
- Animal sites with games/classroom materials + analytics.  
- Disable nonessential tracking/personalized ads until classification.  
- {{SITE_FINDINGS_COPPA}}

### E. Paid-report licensing (TaxDeedPack and similar)
- Whether $149 deliverables are unauthorized practice / misleading; refund caps; processors; hold wording.  
- {{SITE_FINDINGS_TAXDEED}}

### F. News defamation and accuracy
- Confirmed vs reported labeling; primary sources; named individuals.  
- {{SITE_FINDINGS_NEWS}}

### G. Trademarks and DBA
- Clearance for brand portfolio; LLC vs trade-name contracting clarity.  
- {{SITE_FINDINGS_TM}}

### H. CAN-SPAM / outreach
- Suppression, accurate From/subject, physical address, one-click unsubscribe.  
- {{SITE_FINDINGS_EMAIL}}

### I. Accessibility
- WCAG 2.2 AA target; consent UI a11y; no automated “conformance” claim.  
- {{SITE_FINDINGS_A11Y}}

---

## 6. Insurance lines — questions for a broker

| Line | Why ask | Broker questions |
|---|---|---|
| Media liability / publishers E&O | AI news, commentary, rankings content | Does policy cover AI-assisted content, user comments (if any), take-down costs, jurisdictions outside FL? |
| Tech E&O / professional liability | Tools, estimators, paid reports, SEO guides | Are “software/tools as a service” and informational reports covered? Exclusions for professional advice? |
| Cyber / privacy liability | FormSubmit, GA, AdSense, any Workers/APIs, email inbox PII | Breach response, regulator defense, vendor (processor) incidents, consent mismanagement claims? |
| General liability | Premises not primary; still ask | Personal injury advertising injury overlaps? |
| Product liability | Physical prints / murals | Product/completed operations for print partners vs named insured LLC? Hold-harmless with print vendor? |
| Miscellaneous | Domain portfolio | Multi-site schedule; prior-acts; affordable startup limits; exclusions for COPPA or healthcare content |

Bring: domain list, revenue sketch, sample privacy/terms, Moonlit order form flow, TaxDeedPack hold status, list of hazardous tools still live.

---

## 7. Proposed limited-scope engagement letter bullets

1. Written memo prioritizing P0 portfolio issues (IP holds, hazardous content, consent, TaxDeedPack, Moonlit sale formation).  
2. Review of 2–3 template policy stacks (privacy/terms/disclaimer) for reuse.  
3. No opinion letter claiming “full compliance.”  
4. Cap hours: {{HOUR_CAP}}; materials supplied by operator in advance.

---

## 8. Per-site finding placeholders

| Domain | P0 | P1 | Evidence path |
|---|---|---|---|
| moonlitwindows.com | Consent ungated; hanging guide harm; print/AI rights | a11y landmarks; AI label strength | `legal-gate/moonlitwindows/` |
| rankfootprint.com | GA4 ungated; GPC ignored | Paid-scan pages drift; a11y region | `legal-gate/rankfootprint/` |
| {{DOMAIN}} | {{P0}} | {{P1}} | {{PATH}} |
