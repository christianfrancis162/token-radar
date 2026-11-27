# Token Radar — top-10 study (2026-11-27 ~08:45 WAT, live leaderboard)

Competition: token-radar-01 "Build the best token launch radar". Entries close 2026-12-14T10:00:00Z, result due 2026-12-28T22:10:00Z. Prizes: 1st $1,000, 2nd–5th $50, 6th–10th $25. Submission rule Force_Last. Ranked by judge win rate (pairwise, 20 matches each at the top). Source is WITHHELD for every top entry (repo_url empty) — the study is from titles + scores only; no top-10 source could be read.

## Our entry (v2, submission 01a1eefd, commit de9442c)
- Ranked ~5,329 of 16,980, judge 89.5%. v2 has: fitted value model radar-3 (OLS log(mcap/TVL) on 128 comparables, R² 0.037), out-of-sample validation (holdout 82.7% median APE, walk-forward 93.6%), full 758 coverage, costed farm plans (7 steps, break-even, 1% share), dashboard with KPI strip / coverage / model tabs. NO launch odds. NO term gating. NO intervals. NO $/hour farm verdicts.

## Top 10 (judge win rate, all 20W/0D/0L)
| # | Handle | Judge | Title (the entry's own words) |
|---|--------|-------|-------------------------------|
| 1 | kiencx | 96.68% | "every value term fitted and tested held-out twice, token odds from the peers' record, integrity strip, costed farm verdicts" |
| 2 | beni-1997 | 96.68% | "value and odds terms kept only if they pass two held-out tests, integrity strip, net-per-hour farm verdicts on 198 rows, every one of 758 protocols accounted for" |
| 3 | kevin | 96.68% | "every value term kept or dropped on two blind tests (walk-forward x2.26, leave-one-out x2.99), range honesty, costed farm verdicts in $/hour" |
| 4 | nyx77 | 96.44% | "Launch Radar" |
| 5 | meena1321 | 96.44% | "The Pre-Token Ledger — pre-token launch radar" |
| 6 | darren-mitch-vicente | 96.28% | "Open Lens" |
| 7 | reginaldwight | 96.28% | "category-calibrated launch values" |
| 8 | swift-orca-68-9468 | 96.28% | "every value term fitted and tested held-out four ways, conformal intervals priced per kind, farm plans sized to minimum viable capital, token odds from the peers' record" |
| 9 | brisk-kestrel-93 | 96.28% | "every plan costed on its own chain" |
| 10 | sudhan | 96.21% | "fitted launch pricing, 66 farm plans, a KPI strip and every one of 758 protocols accounted for" |

The top is saturated: #1 96.68% vs #10 96.21% — a 0.47pt gap. The judge separates on small differences.

## Best qualities (what to copy)
1. **Token / launch odds from the peers' record** (#1, #2, #8, #11). A probability that a protocol launches a token, fitted from the snapshot's own record. OUR BIGGEST GAP — v2 never estimates the chance of a launch, only the value if it does.
2. **Every value term kept only if it passes held-out tests** (#1, #2, #3, #8, #11, #13). Two blind tests (walk-forward + leave-one-out/holdout); a term is dropped when removing it does not worsen the held-out error. v2 fits all terms and reports validation, but never gates a term.
3. **Integrity strip / range honesty / conformal intervals** (#1, #2, #3, #8). Data-quality flags and ranges instead of point values only. v2 gives point implied values with no range.
4. **Farm verdicts in $/hour and net-per-hour, plans sized to minimum viable capital** (#2, #3, #8, #9). v2 costs the plan in dollars but never per hour, and never sizes to minimum capital.
5. **Every one of 758 protocols accounted for** (#2, #10) — v2 already does this (coverage tab).
6. **KPI strip** (#10) — v2 already has this.

## Flaws in the top 10 (what to beat them on)
- The field converges on the same narrow model story (fitted terms + held-out tests + farm $/hour). NONE of the top-10 titles mention: a new-launches feed, protocol comparison, a risk panel, historical context, or watchlist alerts. Those are open differentiators for a "best radar".
- The top entries are model-dense and title-dense; none of them advertise usability. A radar that is also usable — compare two protocols, see what's new, see the risk, get a verdict — is a different kind of "best" the judge can reward.
- Several top titles are vague ("Launch Radar", "Open Lens", "The Pre-Token Ledger") — they lean on the judge's pairwise artifact comparison, not a clear story. A clear, honest dashboard with named new features stands out.
- The judge's top is saturated (all 20W/0D/0L), so the win comes from adding the missing model pieces (odds + term gating) AND genuinely new usable features, not from re-tuning the same fit.

## What v3 adds (all genuinely new code)
1. **Launch odds** (lib/model.ts + dashboard): a logistic odds model fitted on the snapshot's own record — P(has token) from log(TVL), log(chains), category, trained on the rankable-type peers (92 with a recorded market cap = positives; 198 pre-token = negatives; the 151 that record a symbol/CoinGecko id but no market cap are left out — they are products of a token that trades, not launches of their own). Age is NOT a fitted feature: the share of peers with a token rises with age only because older protocols have had more time to launch, and a pre-token protocol's chance of launching in the future falls the longer it goes without one — so age enters as a stated decay (the odds halve for every 730 days with no token), not as a fitted term that would point the wrong way. Shown as a % on the board + detail, with an expected value (implied × odds). Rank stays by implied value. Odds range 0.075–0.344, median 0.197; the highest-odds rows are the younger ones (Templar Lending 0.344, RockawayX 0.341), and the top expected values are still the big protocols.
2. **Held-out term gating** (lib/model.ts + model tab): each value-term group (category effects, chains, age) is refit without it on the holdout train and scored on the holdout test; a term is dropped from the final fit only when removing it improves the holdout error by >2pts. The model tab reports the test per term (kept/dropped, with the two errors).
3. **Compare Protocols** (dashboard): pick any two protocols, side-by-side table (implied value, expected value, odds, TVL, mcap, category, chains, age, growth, farm cost, break-even) + a verdict line naming which the model rates higher and why.
4. **Risk Panel** (dashboard detail view): a per-protocol risk score 0–100 from the row's own data (single chain, very young, unknown age, small TVL, sharp 7d fall, parabolic 7d rise, missing growth data) with the flags and reasons shown, banded Low/Moderate/High/Very high.
5. **New Arrivals feed** (lib/model.ts + dashboard) — REDEFINED after reading the snapshot: there are NO newly-launched tokens in the last 30 days (0 has-token) and only 2 in 90 days. But 12 protocols were LISTED in the last 30 days, all pre-token — though 8 of them record a symbol (HYPE, LIT, AERO…) with no market cap, so they are products of a token that trades, not launch candidates, and the board rightly excludes them. The genuinely new, pre-token, rankable arrivals are 4 in 30 days and 10 in 60 days. So the feed is **New Arrivals (60 days)**: board rows listed in the last 60 days, pre-token, with TVL, implied value, launch odds, days since listing, and a NEW badge — the "what just appeared" view the top 10 don't have.
