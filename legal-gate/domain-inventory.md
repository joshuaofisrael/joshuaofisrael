# Domain / repo inventory vs brief (2027-01-01)

Sources: owner brief brands; public repos for `joshuaofisrael` (50 listed); live HTTPS probes; crt.sh JSON for selected names (rate-limited); CNAME/README mapping.

**Real geo-IP not used.** crt.sh incomplete under 429s — treat certificate discovery as partial.

## A. Kickoff assumption vs discovery

| Domain | Kickoff note | Discovery |
|---|---|---|
| moonlitwindows.com | “no known repo” | **Repo `promptframed`** — CNAME `moonlitwindows.com`; README Live URL matches |
| rankfootprint.com | “no known repo” | **Repo `maps-rank-tracker`** — CNAME `rankfootprint.com` |

Coordinator patches remain under `legal-gate/` in this portfolio repo for review; implementation PRs should also land in those site repos.

## B. Repo name ≠ domain / brand mismatches

| Repo | Live / intended domain | Notes |
|---|---|---|
| promptframed | moonlitwindows.com | Brand Prompt Framed / Night Windows |
| maps-rank-tracker | rankfootprint.com | README still describes paid grid tracker |
| brickworks | mortarsmash.com | CNAME; **brickworks.app** is a different live product (not LLC-marked in HTML sample) |
| course-review-site | coursegauge.com | Working brand CourseGauge |
| humanoid-news | humanoidbeat.com | Not humanoidnews.com (empty/unrelated title probe) |
| ev-news | evnewsdesk.com | Not evnews.com |
| snakewise | snakewise.org | snakewise.com has historical certs but HTTPS failed in probe |
| pandaswise | pandaswise.com | |
| market-backtest | market-backtest.pages.dev | No apex domain live in probe |
| orphan-well-intel | abandonedoilwells.com “under development” | No orphanwellintel.com |
| off-the-walls | Expo app | No stable marketing domain found |
| ad-frames | sandbox for midterm/general maps | adframes.app exists; ownership not verified as LLC site |
| estranged-family-solutions | no live domain in probe | |
| eye-dilation-drunk | iOS app | |
| joshuaofisrael / .github.io | profile / portfolio | Links only subset of sites |

## C. Live domains probed and responding (LLC portfolio candidates)

coastermap.com, whichcabin.com, gridandpit.com, mapthemidterms.com, mapthegeneral.com, lineupconfirmed.com, whichseating.com, photondispatch.com, mortarsmash.com, whicherrorcode.com, smarttirepicks.com, getgaragedoorquote.com, lastcallfurnishings.com, moonlitwindows.com, snoutswise.com, meowwise.com, whichflbeach.com, whichcarfit.com, taxdeedpack.com, trendsincoming.com, whichseniorplan.com, fiscalhour.com, whichdrivingtest.com, ringzine.com, decidefootball.com, aiheadlinehub.com, viewingready.com, rankfootprint.com, bigcatwise.com, tuskwise.com, noravellestays.com, pickyourrow.com, namedscan.com, restockrally.com, highermathguide.com, simplemacroguide.com, whichfrost.com, whichinkfits.com, snakewise.org, pandaswise.com, humanoidbeat.com, evnewsdesk.com, coursegauge.com, plus stubs/edges: abandonedoilwells.com, market-backtest.pages.dev.

## D. Cross-links

- Portfolio GitHub README / joshuaofisrael.github.io links a **small** subset (midterm-map, animal github.io paths, promptframed github.io, namedscan, mapthemidterms) — not the full 44.  
- Moonlit Terms name brands: Moonlit Windows, Night Windows, Night Shade Art, Prompt Framed.  
- nightshadeart.com resolves to a Wix site — **not** clearly the same stack; treat as possible brand collision / separate property until Joshua confirms.  
- nightwindows.com live title “Night Windows” but sample HTML lacked Joshua markers — confirm ownership.  
- RankFootprint disclaimer: not affiliated with Google.

## E. Discrepancies to flag for Joshua

1. “No repo” domains actually map to **promptframed** and **maps-rank-tracker**.  
2. **brickworks** repo → mortarsmash.com; separate **brickworks.app** may be unrelated.  
3. News repos use **humanoidbeat.com** / **evnewsdesk.com**, not the obvious `.com` names from repo titles.  
4. SnakeWise is on **.org**.  
5. Extra repos without clear apex in the 44 list: market-backtest, orphan-well-intel, off-the-walls, ad-frames, estranged-family-solutions, eye-dilation-drunk, coursegauge naming.  
6. Historical crt.sh for moonlitwindows.com shows older unrelated hostnames (`thewordofcas.moonlitwindows.com`) — prior registrant noise; current Let’s Encrypt certs for apex/www observed.
