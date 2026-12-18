# Winner Recommender — status and findings

Two systems live in this repo.

- **v1** — everything outside `v2/`. The original recommender. **Still running**:
  it emails picks every Friday (`[v1] Winner Picks …`) via four GitHub Actions.
- **v2** — everything under `v2/`. A rebuild that became an investigation.
  Postgres on Supabase, 8,700+ matches, models, a validated test harness.
  **v2's model is retired (2026-12-18)**: the user judged v1 better. Its
  odds-event linking, price fetch, picker and Friday email no longer run, so
  v2 spends no Odds API credits. What still runs under `v2/` is v1's plumbing:
  results/fixtures ingest, v1 pick tracking and settlement, and the dashboard.

**Read `v2/docs/FINDINGS.md` before proposing any strategy.** Every measurement
is recorded there with the number that killed it. This file summarises.

---

## Headline: no demonstrated edge

Seven theses tested against real closing prices. All dead.

| thesis | result |
|---|---|
| v1's track record | **fabricated** — 27 of 29 "settled" weeks were backtest rows loaded into the live table |
| model beats market on cards | loses (−5% vs Pinnacle's own price) |
| model beats market on corners | matches Brier, never beats |
| cards handicap from fouls | loses |
| line shopping, soft book vs sharp | −3.9% to −46% held out, monotonically worse with more edge demanded |
| 86 systematic category rules | best is the **40th percentile of pure noise** |
| v1's draw filter | real skill (25.3% → 31.6%) but **exactly break-even** |

Live record since March 2026 (`v1_live_record`, auto-settled): slips **5 won /
6 lost, −6.2%**; draw singles **6 of 8, +170%**; overall +12.9u on 19 bets. The
draws are a 1-in-185 run on a strategy measured as break-even — a hot streak,
not evidence.

**The market prices these sports efficiently and our data holds nothing it
lacks.** Anything claiming otherwise needs to clear the gates below.

---

## Traps that have already cost real money, or cost trust

1. **Prices must be observed, not assumed.** v1 hardcoded **1.50** for cards
   Over 3.5 across 32 picks. 1win actually pays 1.36–2.00 and it varies by
   match. Every v1 EV number rests on a price that does not exist.
2. **A second yellow is one booking, not two.** SofaScore counts it twice -
   in the yellow total as a booking, and in the red total as the dismissal -
   so `yellows + 2*reds` counts that player four times where a book counts
   three. Freiburg v Schalke (2026-10-11) was 5 cards, not 6. Use
   `v2.model.features.cards_book`, which subtracts `second_yellow_reds`.
   **Open limitation:** 32% of reds are second yellows, but only the 243
   SofaScore-sourced matches can be resolved - the 1,343 football-data matches
   holding a red have no SofaScore id, and the two sources share no fixtures,
   so football-data's own convention is untested. Those rows keep the old
   figure; roughly 430 of them may be one card high, biased toward Over.
3. **Books settle a red card as TWO cards.** We modelled yellows only, which
   undercounts every match, made every Under look cheap, and manufactured a
   "+16.8% edge" that vanished on correction.
4. **1win prices YELLOWS; Pinnacle prices CARDS.** Different quantities. Reading
   the gap as a pricing bias produced a losing recommendation with a
   predictable sign.
5. **Opening odds are not closing odds.** `PSH`/`Avg>2.5` are the OPEN;
   `PSCH`/`AvgC>2.5` are the CLOSE. Beating an opening line is easy and
   meaningless. This error was made twice.
6. **Statistical significance is not money.** A perfectly efficient market threw
   off `c=+0.507, p=0.044`. Only the money test caught it.
7. **A freshness check must ask a question the data can answer.** "Is the
   newest result less than 8 days old" cannot distinguish a broken ingest from
   nobody playing football. Fixtures stopped on 20 Sep 2026 and resumed on
   9 Oct; the daily job failed and emailed an alert every morning for eleven
   days with nothing wrong. Ask instead whether any match that has been
   **played** is missing its result — a quiet fortnight passes that, a broken
   ingest does not. A false alarm every day is worse than no alarm, because it
   trains you to ignore the real one.
8. **A fixture can leave the schedule without being played.** Levante v
   Athletic Club, 16 Sep 2026, postponed. The forward-looking fixtures ingest
   never revisits a past kickoff, so the row sat as `scheduled` with no stats,
   indistinguishable from a fetch we had missed. `reconcile_scheduled()` in
   `v2/ingest/results.py` re-checks past-kickoff scheduled rows at source.
9. **The pipeline is only as long as its shortest link.** The daily job
   ingested results and nothing else — no fixtures, no Odds API event mapping,
   no prices. The picker reported "0 upcoming fixtures" for weeks. Both it and
   the price fetch require `odds_api_event_id`, and **nothing in the job ever
   wrote one**; the linking step (`v2/scripts/map_odds_events.py`, 0 credits)
   existed but was never scheduled.
10. **Schedules only fire from the default branch, which here is `master`.**
   Work committed to `v2-init` changes nothing that runs. Check
   `git rev-parse --abbrev-ref HEAD` before assuming a fix is live.
11. **Silent success is the house bug.** v1's ingest printed "0 rows updated" and
   exited 0 for five months. Since then: a pipeline masking an exit code through
   `grep`, and an `ON CONFLICT` discarding every row while reporting success.
   **A job that writes nothing when it should write something must fail** - but
   "should" has to be computed, not assumed. `ingest-results` now passes
   `expect_rows=False`, because the stronger guarantee lives in the assertion.

---

## Gates any new strategy must clear

Non-negotiable, and each exists because something failed without it.

- **Out-of-sample money test with edge monotonicity.** ROI must not decline as
  the minimum edge rises. Noise gets worse when you demand more edge, because
  filtering for your largest disagreements concentrates your own errors.
- **Held-out period, read once.** Thresholds fit on train only.
- **Permutation null over the whole search.** With 79 rules and ~57 bets each,
  a pure-noise null produces a best-rule ROI of **+49% median**. Report where
  the observed best sits in that distribution.
- **Sanity ceiling.** A probability more than ~10 points from a sharp book is a
  bug, not an edge. Discard it and find the bug.
- **Pre-register** markets, sample, split and thresholds before fetching odds.
- **Report n and a bootstrap CI on everything.** Most samples here are 8–150.

---

## What runs

**Cron times are not delivery times.** GitHub's scheduled-workflow queue starts
these 4.5–7.8 hours late in this repo (a 05:15 cron has begun anywhere from
09:49 to 13:05). Every cron below is therefore set ~6 hours earlier than the
hour wanted, and staggered so each job still lands after the one it depends on
at both ends of that spread. The "lands" column is what to expect.

| workflow | cron (UTC) | lands (UTC) | does |
|---|---|---|---|
| `v1 — Fetch Odds` | `0 20 * * *` | 00:30–03:50 | works; prunes `odds_raw` and refuses to pass 90 MB |
| `daily — results, v1 record, dashboard` (`v2-daily.yml`) | `0 21 * * *` | 01:30–04:50 | results → reconcile → fixtures → track/settle v1 → settle → assert → dashboard. SofaScore + Supabase only, no Odds API |
| `v2 — publish dashboard` | `0 1 * * *` | 05:30–08:50 | rebuilds the page itself and deploys to Pages |
| `v1 — Send Weekly Picks` | `0 1 * * 5` | 05:30–08:50 | syncs history from Postgres, then emails picks (no measured edge) |
| `v2 — email weekly picks` | manual only | — | retired 2026-12-18 with v2's picker |
| `v1 — Fetch Match Results` | disabled | — | **broken since March** — reads gitignored CSVs, never wrote a row. Superseded by the Postgres sync |
| `v1 — Auto-fill Pick Results` | disabled | — | broken, depended on the above |

Every step of `v2 — daily` is `continue-on-error` with an `id`; a single gate at
the end prints each outcome and fails the run if any failed. This replaced two
mid-pipeline guards that exited 1 immediately, so one broken step starved
everything behind it — five days with no fixtures, prices, picks or dashboard
because a status spelling was unmapped.

v2's picker records what it *would* bet plus a `qualifies` flag, so v1 (picks
every week) and v2 (picks only on a passing gate) can be compared over a
season. (Retired 2026-12-18; the code is kept, nothing schedules it.) From 9 Oct to 18 Dec 2026 it also emailed those recorded picks on Fridays — it
**reads the database rather than recomputing**, because an email that could
disagree with the tracked record would make the record worthless.

v1's Friday job now calls `v2/scripts/sync_v1_history.py` first — this is why the daily ingest must keep running even with v2's model retired, so both
systems run on the same current results. Before that, v1's yellow-card
averages came from a table frozen at 2026-03-09 and its `yc_pred >= 6.0` gate
had been unreachable for seven months — v1 could not emit a card pick at all,
which is the market it was kept for.

Supabase free tier **pauses after ~7 idle days** — it has done so twice, both
times silently. The daily job exists partly to keep it warm and fails loudly if
it cannot connect.

---

## Key paths

```
v2/docs/FINDINGS.md          every measurement, including the negative ones
v2/docs/PREREGISTRATION*.md  commitments made before results were seen
v2/model/experiment.py       edge_monotonicity, BH-FDR, the gates
v2/model/markets.py          settlement (pushes, handicap +0.5/-0.5 asymmetry)
v2/model/onewin.py           1win pricing: yellows = Pinnacle cards − 2×reds
v2/scripts/build_feature_mart.py   team_match_form + match_features
v2/ingest/v1_picks.py        records and settles v1's picks automatically
v2/recommend/picks.py        v2's picker
```

Run anything with `PYTHONPATH=. v2/.venv/bin/python -m <module>`.

---

## What NOT to do

- **Do not bet on v1's output.** It has no measured edge and its stated odds for
  cards legs are fictional.
- **Do not add legs to a slip.** Same picks bet as singles returned +88%; bundled
  into accumulators, −5%. Every extra leg multiplies the margin against you.
- **Do not report a hit rate without its price.** 90% rules exist in abundance
  and pay 1.13. Hit rate and price are the same number.
- **Do not slice by league/team hunting for a winner.** With four leagues, a
  pure-noise null gives a best-league ROI of +17% half the time.
- **Do not name a market after one of its lines.** v2 filed every cards pick
  as `YC Over 3.5` whatever line it took, so an Over 4.5 bet was recorded as
  Over 3.5 and an Under 3.5 bet as an Over. Store the line taken; group the
  family for display only.
- **Do not pass an upstream enum through to the database.** SofaScore says
  `canceled`, the schema says `cancelled`. One letter failed `v2-daily` five
  mornings running *and* let cancelled fixtures back into the schedule every
  day, where they looked like results we had failed to fetch. Map it, return
  `None` for anything unrecognised, and never guess.
- **Do not map team names by similarity score.** `Malaga CF` scores 0.62
  against `Mallorca`; `Hull City` and `Coventry City` both score 0.40 against
  `Man City`. A missing team is visible, a wrong team is not.
- **Do not trust a derived price.** The 1win price model has ~21% error on
  low-profile fixtures. Capture real quotes before claiming edge.
- **Do not delete a negative result.** They are the most valuable thing here.
