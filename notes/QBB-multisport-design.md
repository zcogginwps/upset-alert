# QBB multi-sport — league catalog, UI spec, and cross-sport tiers

Working design doc, started 2026-12-01. Supersedes nothing; it sits alongside
`Multi-League-Football-Handoff.md` and `QBB-Hoops-MultiLeague-Handoff.md`, which remain the
source of truth for the engine, the ESPN quirks, and the App Store work.

Everything marked **measured** was computed from live ESPN responses on 2026-12-01, with the
sample size given. Everything marked **estimate** is not yet checked.

---

## 1. Product spec (Zane, 2026-12-01)

The app is called **QBB / Quad Box Buddy** — the point is to tell you what to turn on, so the
league set is scoped to *sports that are normally televised*.

### Settings button (new)

A settings entry point in the header. Contains:

1. **Leagues** — every supported league with a checkbox. Checking a league makes it available
   in the main view's league dropdown. Unchecked leagues disappear from the app entirely.
2. **Favorite teams** — moved here out of the header. (Today it is a header button in both
   existing apps.)

### League dropdown (main view)

Sits in the header where the rankings/week controls are now.

- Lists only the leagues checked in Settings.
- Includes a **Favorites** entry, which shows favorite teams' games across all checked leagues.
- At the very top of the dropdown: a **"Combine Selected Leagues"** checkbox.
  - **Unchecked** (default): single-select. One league at a time. The dropdown behaves like a
    plain picker.
  - **Checked**: a checkbox appears beside every league name and any number can be selected.
    All selected leagues render into one board.
- Switching leagues keeps the layout identical. Only the conference/division filter chips
  change to that league's own conferences or divisions.
- In combined mode the conference/division list would get long, so it becomes an
  **expandable section per league — collapsed by default**, scrollable when opened.

### Carried forward from the existing apps

Static HTML + CSS + vanilla JS, no build step, no server. Namespaced localStorage per league.
One ESPN data-layer module. `bump.sh` + `version.json` self-update. `?demo` mode built early.
Everything else in the two handoffs.

---

## 2. League catalog — verified ESPN slugs

> **Status, 2026-12-07.** All of Tier A and most of Tier B and C shipped, taking the app to
> **39 leagues**. Everything below is still the record of what was surveyed; what actually
> went in, and what was deliberately left out and why, is in the QBB README's "What it does".
> Short version: all of Tier A; from Tier B everything except Liga MX and the non-US additions;
> from Tier C golf (already in) plus ATP and WTA; from Tier D the two extra golf tours and the
> three lacrosse leagues. Racing and UFC need engines the app does not have — racing has no
> margin at all, only position and gap. Euroleague returns zero games on every date tried and
> the FIFA Club World Cup is frozen on season 2025, so both are out despite a 200.


Endpoint pattern, no key, `access-control-allow-origin: *`:

```
https://site.api.espn.com/apis/site/v2/sports/<sport>/<league>/scoreboard
```

All of the following returned HTTP 200 with a current season on 2026-12-01.

### Tier A — ship in v1

| Sport | League | slug | cal | Season |
|---|---|---|---|---|
| football | NFL | `football/nfl` | list (week) | Sep–Feb |
| football | NCAAF | `football/college-football` | list (week) | Aug–Jan |
| basketball | NBA | `basketball/nba` | day | Oct–Jun |
| basketball | NCAAM | `basketball/mens-college-basketball` | day | Nov–Apr |
| basketball | NCAAW | `basketball/womens-college-basketball` | day | Nov–Apr |
| basketball | WNBA | `basketball/wnba` | day | May–Oct |
| hockey | NHL | `hockey/nhl` | day | Oct–Jun |
| baseball | MLB | `baseball/mlb` | day | Mar–Oct |
| soccer | MLS | `soccer/usa.1` | day | Feb–Dec |
| soccer | Premier League | `soccer/eng.1` | day | Aug–May |
| soccer | Champions League | `soccer/uefa.champions` | list | Sep–Jun |

### Tier B — high value, add next

| Sport | League | slug |
|---|---|---|
| baseball | College Baseball | `baseball/college-baseball` |
| baseball | **College Softball** | `baseball/college-softball` ← *not* under `softball/` |
| volleyball | NCAA Women's Volleyball | `volleyball/womens-college-volleyball` |
| hockey | PWHL | `hockey/pwhl` |
| hockey | NCAA Men's Hockey | `hockey/mens-college-hockey` |
| hockey | NCAA Women's Hockey | `hockey/womens-college-hockey` |
| football | UFL | `football/ufl` |
| basketball | G League | `basketball/nba-development` |
| soccer | Europa League | `soccer/uefa.europa` |
| soccer | Conference League | `soccer/uefa.europa.conf` |
| soccer | La Liga / Serie A / Bundesliga / Ligue 1 | `soccer/esp.1` `ita.1` `ger.1` `fra.1` |
| soccer | Liga MX | `soccer/mex.1` |
| soccer | NWSL | `soccer/usa.nwsl` |
| soccer | NCAA Soccer M / W | `soccer/usa.ncaa.m.1` / `usa.ncaa.w.1` |

### Tier C — different engine required (see §6)

| Sport | League | slug | Note |
|---|---|---|---|
| golf | PGA Tour | `golf/pga` | leaderboard, one card per tournament |
| golf | LPGA / Champions | `golf/lpga` `golf/champions-tour` | same |
| tennis | ATP / WTA | `tennis/atp` `tennis/wta` | tournament → groupings → matches |

### Tier D — cheap once the engines exist

`soccer/eng.2` (EFL Championship), `eng.fa`, `eng.league_cup`, `conmebol.libertadores`,
`ksa.1`, `ned.1`, `por.1`, `sco.1`, `usa.usl.1`, `uefa.nations`, `fifa.cwc`,
`basketball/euroleague`, `basketball/nbl`, `lacrosse/mens-college-lacrosse`,
`lacrosse/womens-college-lacrosse`, `lacrosse/pll`, `volleyball/mens-college-volleyball`,
`australian-football/afl`, `racing/f1`, `racing/nascar-premier`, `racing/irl`, `mma/ufc`.

Racing shares the golf leaderboard engine. UFC is event-based with no live score to sort.

`golf/liv` returns 200 and a current season, but **LIV is deliberately excluded** — Zane's call,
2026-12-02. Do not re-add it.

### Not available — verified, do not plan around these

The core API lists exactly 17 sports: australian-football, baseball, basketball, cricket,
field-hockey, football, golf, hockey, lacrosse, mma, racing, rugby, rugby-league, soccer,
tennis, volleyball, water-polo.

- **No softball sport** — college softball is served under `baseball/college-softball`.
- **No wrestling, gymnastics, swimming, or track** at any slug tried. These are televised
  (NCAA wrestling, SEC gymnastics) but there is no ESPN feed, so they are out unless another
  source is found.
- **rugby, rugby-league, cricket, field-hockey, water-polo** are listed as sports but every
  league slug tried returned 400/404. Needs a league-index walk if ever wanted.
- **CFL** returns season **2022** — stale, ESPN stopped covering it. **XFL** defunct (2023).
- `nfl-preseason`, `usfl`, `arena-football`, `golf/ryder-cup` → HTTP 400.

---

## 3. Verified per-sport data findings

These are new and they change the design.

### The betting line is only a point spread in football and basketball

`odds` payloads carry `spread`, but it means different things:

| Sport | `spread` | What it actually is |
|---|---|---|
| NFL / NCAAF | −2.5, −7, … | real point spread |
| NBA / NCAAM | −1.5, −8, … | real point spread |
| NHL | always ±1.5 | **puck line** — constant, useless as a closeness measure |
| MLB | always ±1.5 | **run line** — same |
| Soccer | ±0.5, ±1.5 | **goal line** — coarse, 3-way |

But **every** sport carries, on the same payload:

- `homeTeamOdds.moneyLine` / `awayTeamOdds.moneyLine` (American, numeric), plus
  `drawOdds.moneyLine` for soccer;
- `homeTeamOdds.favorite` / `.underdog` booleans (authoritative — the sign of `spread` is not);
- `overUnder` — the market's expected total.

> **Conclusion: the cross-sport primitive for "who is favored and by how much" is the
> moneyline-implied win probability, not the spread.** Convert American odds to an implied
> probability, de-vig across the sides, and every upset rule works in every sport. Keep the
> point spread as a bonus input where it is continuous (football, basketball).

No odds at all on: college softball, PLL, NCAA volleyball (sampled finals returned `items: []`).
Those leagues need the line-free alert set the basketball handoff already calls for.

### `overUnder` replaces the guessed early-game term

The NCAAM reach curve's early regime is `total/7`. Substituting
`2 × CAP × pointsScored / overUnder` reproduces it to within 5% at every point in a game and
generalizes to every sport without a new constant. Use the market total.

### Other shapes

- **Soccer's clock counts UP** (`clock: "90'+8'"`, `period` 1 or 2, `STATUS_FULL_TIME`). Every
  `secondsLeft()` assumption inverts. No `linescores` at all.
- **Baseball/softball have no clock** — `period` is the inning, `clock` is null. `linescores`
  are per-inning. `hits` and `errors` are on the competitor.
- **Volleyball**: `score` is **sets won** (0–3); `linescores` are **points per set** with a
  `winner` flag per set. So the current set is the last linescore entry.
- **Golf**: the event is a tournament, `competitors` are ~20–150 athletes with `linescores`
  per round and `score` as "E" / "-5". `event.major` is a boolean — free prestige weighting.
- **Tennis**: the event is a tournament with a `groupings` array; matches live inside the
  groupings, not at the event level. `event.major` exists here too.
  **UNVERIFIED:** the live match shape. No ATP/WTA tournament was in progress on 2026-12-01,
  so `groupings` came back empty. Check during a live event before building tennis.
- **MLB in December** returns 16 `STATUS_SCHEDULED` events tagged season 2027. The scoreboard
  serves future games in the offseason, so an "is this league in season" check cannot just
  count events.
- `hockey/nhl`, `baseball/mlb`, `basketball/nba` all report season **2027** on 2026-12-01 while
  the soccer and college-football feeds report **2026**. Never assume the season year matches
  the calendar year.

---

## 4. Measured margin distributions

Final scores only. `sd` is the standard deviation of the signed final margin (home − away) —
the volatility measure the tier framework normalizes on. Pulled 2026-12-01.

**College leagues are split by `competition.conferenceCompetition`**, which is a reliable
boolean for football and basketball (and absent — null — for hockey, lacrosse and soccer).
That flag is the correct way to isolate conference play; week numbers are a poor proxy.

| League | n | median total | median margin | **sd** | p75 margin | ≤1 unit |
|---|---|---|---|---|---|---|
| NFL | 179 | 45 | 8 | **13.52** | 17 | 2.2% |
| NCAAF — conference | 381 | 51 | 12 | **19.18** | 23 | 4.2% |
| NCAAF — non-conference | 390 | 54 | 21.5 | 25.03 | 35 | 2.8% |
| UFL | 40 | 44.5 | 7 | **12.18** | 15 | 2.5% |
| NBA (Jan–Apr) | 226 | 228 | 10 | **16.07** | 18 | 4.0% |
| NCAAM — conference (Jan–Mar) | 1,632 | 148 | 9 | **13.46** | 15 | 6.2% |
| NCAAW — conference (Jan–Feb) | 1,420 | 130 | 11 | **17.10** | 18 | 2.7% |
| WNBA — full 2026 season | 116 | 172 | 10 | **13.81** | 16 | 6.9% |
| G League (Jan–Mar) | 133 | 234 | 8 | **13.70** | 15 | 3.8% |
| NHL | 136 | 7 | 2 | **2.42** | 3 | 39.0% |
| NCAA men's hockey | 272 | 6 | 2 | **2.82** | 3 | 34.2% |
| NCAA women's hockey | 128 | 5 | 2 | **3.30** | 4 | 39.8% |
| PWHL | 29 | 4 | 2 | 2.11 | 2.5 | 48.3% |
| MLB | 254 | 8 | 3 | **4.37** | 5 | 29.1% |
| College baseball | 803 | 13 | 4 | **6.02** | 7 | 21.2% |
| College softball | 448 | 9 | 4 | **6.00** | 8 | 19.4% |
| MLS | 270 | 3 | 1 | **1.75** | 2 | 63.7% |
| Premier League | 60 | 2 | 1 | 1.58 | 2 | 63.3% |
| La Liga / Serie A / Bundesliga / Ligue 1 | 141 | 3 | 1 | 1.73–2.65 | 2 | 48–65% |
| Liga MX | 97 | 3 | 1 | 1.75 | 2 | 63.9% |
| NWSL | 58 | 3 | 1 | 1.87 | 2 | 63.8% |
| Champions League | 35 | 3 | 2 | **2.23** | 3 | 48.6% |
| NCAA soccer M / W | 647 / 1,079 | 3 | 1 | **2.18 / 2.40** | 2 | 55% |
| NCAA men's lacrosse | 155 | 23 | 4 | **6.68** | 8 | 20.6% |
| PLL | 27 | 23 | 3 | 5.24 | 7 | 14.8% |
| NCAA W volleyball (sets) | 895 | 4 | 2 | 2.34 | 3 | 21.5% |
| AFL | 27 | 174 | 26 | 35.82 | 45 | 11.1% |

### Findings that changed the design

1. **The November college bias is real and large.** NCAAM's median margin is 20.5 in November
   against **9** in conference play; NCAAW's is 34 against **11**. NCAAF non-conference sd is
   25.03 against **19.18** in conference play. Calibrate on conference play only.
2. **NBA and NCAAM conference play have nearly the same margin distribution** — median 10 vs 9,
   sd 16.07 vs 13.46 — despite the NBA scoring 50% more points. So the basketball handoff's
   advice to scale NBA by median total (**×1.5**) is wrong; it would make NBA band 1 far too
   wide. The correct factor is **×1.19**.
3. **WNBA can be calibrated now.** The handoff says to wait until April. The full 2026 season
   (May–Oct) is complete and still in the feed: 116 games, sd **13.81**, almost identical to
   NCAAM. No need to wait.
4. **The sd anchor validated itself.** NCAAM conference play measured **13.46**; the value
   derived from the app's own calibrated constants before measuring was 13.4.

---

## 5. The cross-sport tier framework

The answer to "how do we rank each sport together" is that the existing basketball engine is
**already dimensionless** — it divides a margin by a "reach" and the band cuts are ratios. No
cross-sport fudge factor is needed. What each sport must supply is its own reach, expressed so
that a band means the same thing everywhere, and the unit that does that is **the standard
deviation of that sport's final margin**.

### The universal curve

```
reach = max(
          min( max( 2*CAP*pointsScored/overUnder , FLOOR ),   // early: market-total scaled
               CAP,                                            // middle: flat
               PACE*fractionOfGameLeft + BASE ),               // endgame: clock takes over
          ONE_SCORING_UNIT )                                   // never below one score

A     = max(margin, half a unit) / reach
bands = A <= 1.0 | <= 2.0 | <= 3.2 | beyond
```

with, for every sport,

| constant | value | in NCAAM terms |
|---|---|---|
| `CAP` | **0.743 × sd** | 10 |
| `FLOOR` | **0.446 × sd** | 6 |
| `BASE` | **0.186 × sd** | 2.5 |
| `PACE` | **4.46 × sd** per full game of clock | 1.5/min × 40 min |
| `ALWAYS_REACH_MARGIN` | **0.371 × sd**, floored at one unit | 5 |
| `BAND_CUTS`, `BAND_SLACK` | unchanged — they are ratios | 1.0/2.0/3.2, 10% |

Those multipliers are NCAAM's own calibrated constants divided by its measured sd, so
substituting them back reproduces its published reach table exactly (halftime 10.0, 10 min left
10.0, 2 min left 5.5). **NCAAM stays exactly as calibrated** and every other league is expressed
in the same language.

Two additions the generalization forced:

- **`max(reach, ONE_SCORING_UNIT)`.** Without it the clock taper drives reach below one goal
  late in a soccer or hockey game and the smallest possible non-zero margin lands in band 3.
- **`fractionOfGameLeft` replaces minutes**, so a 48-minute NBA game, a 60-minute NFL game and a
  90-minute soccer match taper on the same schedule. Football's stopped clock means its last two
  minutes hold far more plays than two minutes elsewhere — flagged for measurement.

### Per-league constants, from measured sd

| league | CAP | FLOOR | BASE | always band 1 |
|---|---|---|---|---|
| NFL | 10.0 | 6.0 | 2.51 | 5.0 |
| NCAAF conf | 14.2 | 8.5 | 3.56 | 7.1 |
| UFL | 9.0 | 5.4 | 2.26 | 4.5 |
| NBA | 11.9 | 7.2 | 2.98 | 6.0 |
| NCAAM conf | 10.0 | 6.0 | 2.50 | 5.0 |
| NCAAW conf | 12.7 | 7.6 | 3.18 | 6.4 |
| WNBA | 10.3 | 6.2 | 2.57 | 5.1 |
| G League | 10.2 | 6.1 | 2.54 | 5.1 |
| NHL | 1.8 | 1.1 | 0.45 | 1.0 |
| NCAA M hockey | 2.1 | 1.3 | 0.52 | 1.0 |
| NCAA W hockey | 2.5 | 1.5 | 0.61 | 1.2 |
| MLB | 3.2 | 1.9 | 0.81 | 1.6 |
| College baseball | 4.5 | 2.7 | 1.12 | 2.2 |
| College softball | 4.5 | 2.7 | 1.11 | 2.2 |
| Soccer (top-5 / MLS) | 1.3 | 0.8 | 0.33 | 1.0 |
| Soccer (UCL) | 1.7 | 1.0 | 0.41 | 1.0 |
| NCAA soccer | 1.7 | 1.0 | 0.43 | 1.0 |
| NCAA M lacrosse | 5.0 | 3.0 | 1.24 | 2.5 |
| PLL | 3.9 | 2.3 | 0.97 | 1.9 |

### The band tables, side by side

Read a row as "at this moment, a deficit this size is still band 1 / 2 / 3."

| league | sd | sample | 10% in | halfway | final 5% | final 2% |
|---|---|---|---|---|---|---|
| **NFL** | 13.52 | n=179 | 6.0/12/19 | 10.0/20/32 | 5.5/11/18 | 3.7/7/12 |
| **NCAAF conf** | 19.18 | n=381 | 8.5/17/27 | 14.2/28/46 | 7.8/16/25 | 5.3/11/17 |
| **UFL** | 12.18 | n=40 | 5.4/11/17 | 9.0/18/29 | 5.0/10/16 | 3.3/7/11 |
| **NBA** | 16.07 | n=226 | 7.2/14/23 | 11.9/24/38 | 6.6/13/21 | 4.4/9/14 |
| **NCAAM conf** | 13.46 | n=1632 | 6.0/12/19 | 10.0/20/32 | 5.5/11/18 | 3.7/7/12 |
| **NCAAW conf** | 17.10 | n=1420 | 7.6/15/24 | 12.7/25/41 | 7.0/14/22 | 4.7/9/15 |
| **WNBA** | 13.81 | n=116 | 6.2/12/20 | 10.3/21/33 | 5.6/11/18 | 3.8/8/12 |
| **G League** | 13.70 | n=133 | 6.1/12/20 | 10.2/20/33 | 5.6/11/18 | 3.8/8/12 |
| **NHL** | 2.42 | n=136 | 1.1/2/3 | 1.8/4/6 | 1.0/2/3 | 1.0/2/3 |
| **NCAA M hockey** | 2.82 | n=272 | 1.3/3/4 | 2.1/4/7 | 1.2/2/4 | 1.0/2/3 |
| **NCAA W hockey** | 3.30 | n=128 | 1.5/3/5 | 2.5/5/8 | 1.3/3/4 | 1.0/2/3 |
| **MLB** | 4.37 | n=254 | 1.9/4/6 | 3.2/6/10 | 1.8/4/6 | 1.2/2/4 |
| **Coll. baseball** | 6.02 | n=803 | 2.7/5/9 | 4.5/9/14 | 2.5/5/8 | 1.7/3/5 |
| **Coll. softball** | 6.00 | n=448 | 2.7/5/9 | 4.5/9/14 | 2.5/5/8 | 1.6/3/5 |
| **Soccer top-5** | 1.80 | n=270 | 1.0/2/3 | 1.3/3/4 | 1.0/2/3 | 1.0/2/3 |
| **Soccer UCL** | 2.23 | n=35 | 1.0/2/3 | 1.7/3/5 | 1.0/2/3 | 1.0/2/3 |
| **NCAA soccer** | 2.30 | n=1079 | 1.0/2/3 | 1.7/3/5 | 1.0/2/3 | 1.0/2/3 |
| **NCAA lax M** | 6.68 | n=155 | 3.0/6/10 | 5.0/10/16 | 2.7/5/9 | 1.8/4/6 |
| **PLL** | 5.24 | n=27 | 2.3/5/7 | 3.9/8/12 | 2.1/4/7 | 1.4/3/5 |

Halfway and three-quarters are identical because the flat `CAP` regime binds across the whole
middle of a game — that is the curve working as designed.

Sanity checks that came out right without tuning:

- NFL band 1 late is **a field goal** and band 2 **a touchdown**; at halftime band 1 is within 10,
  so a two-score game at the half is band 2.
- NCAAF band 1 at halftime is **within 14** — two scores, which is how football fans talk.
- MLB band 1 in the 9th is **within 3** — a grand slam ties it. One out left: within 1.
- NHL band 1 is **one goal, always**, the floor doing its job.

---

## 5b. Pure equal footing — decision and what it costs

**Decided 2026-12-01: pure equal footing.** No per-league prominence or interest weight. The
combined board is ordered only by how unusual the game is for its own sport. A band-1 Tuesday
G League game therefore outranks a band-2 Monday Night Football game, deliberately.

That choice makes calibration load-bearing, so it was tested. For every league, the share of
**final** margins landing in each band at the endgame reach:

| league | n | band 1 | band 2 | band 3 | band 4 |
|---|---|---|---|---|---|
| NCAAF conf | 571 | 26.8% | 21.2% | 14.4% | 37.7% |
| NFL | 179 | 24.0% | 25.1% | 11.7% | 39.1% |
| NCAA lax M | 155 | 20.6% | 20.6% | 17.4% | 41.3% |
| NBA | 226 | 20.4% | 22.6% | 23.9% | 33.2% |
| WNBA | 116 | 19.8% | 14.7% | 25.9% | 39.7% |
| NCAAM conf | 1,612 | 19.4% | 24.7% | 20.2% | 35.7% |
| College baseball | 876 | 19.2% | 23.6% | 19.1% | 38.1% |
| College softball | 480 | 17.5% | 25.0% | 17.1% | 40.4% |
| NCAAW conf | 1,400 | 17.2% | 25.1% | 25.3% | 32.4% |
| — | | | | | |
| MLB | 374 | **32.1%** | 19.5% | 12.0% | 36.4% |
| NCAA hockey | 272 | **34.2%** | 21.7% | 22.1% | 22.1% |
| NHL | 169 | **42.6%** | 16.6% | 26.6% | 14.2% |
| NCAA soccer W | 1,079 | **55.1%** | 21.0% | 11.6% | 12.2% |
| EPL | 34 | **64.7%** | 14.7% | 14.7% | 5.9% |
| MLS | 88 | **69.3%** | 17.0% | 6.8% | 6.8% |

**The sd normalization works, and it works well, for every sport with a continuous margin.**
Nine leagues across four sports land in a 17–27% band-1 cluster with no per-sport tuning. That
is the result that makes a combined board possible at all.

**It breaks for the quantized sports.** Soccer puts 55–69% of its games in band 1 and the NHL
42.6%, against NCAAW's 17.2% — a 4× imbalance. The cause is not the sd scaling; it is that the
margin is an integer and one goal is the smallest non-zero value there is. 65% of soccer games
finish within one goal, a one-goal game must be band 1, and no choice of constants can
subdivide that.

So under pure equal footing, **soccer and hockey will own the top of the combined board** unless
band 1 is given something to sort by other than margin. Two measures, neither of which is a
prominence weight, so both are consistent with the decision:

1. **Per-league band cuts.** Replace the fixed `[1.0, 2.0, 3.2]` with cuts calibrated per league
   so the band shares match the 17–27% target. For the continuous-margin sports this is a small
   adjustment. For soccer it is impossible on margin alone, which leads to:
2. **A within-band discriminator for the quantized sports**, so band 1 can be *ordered*
   internally even though it cannot be subdivided. All of these are in the feed:
   - moneyline-implied pregame win probability, so a 1-0 underdog lead ranks above a 1-0
     favourite lead (available for every sport — see §3);
   - ESPN's live win probability (`situation.lastPlay.probability`, verified for basketball,
     **unverified for hockey, soccer and baseball**);
   - sport-specific urgency: empty net and power play (hockey), minute elapsed and red cards
     (soccer), bases-and-outs leverage (baseball).

The honest framing: equal footing is the right call for the product, and it is what makes
"the most interesting game on television right now, whatever sport it is" a real claim rather
than a popularity ranking. But it converts the quantized sports from a calibration detail into
required engineering. Budget for it.

### Cross-sport tiebreak inside a band

Within a sport the sort is `starred → band → least time left → margin`. Across sports "2 minutes
left" is not comparable: two minutes of NFL is roughly ten real minutes, two of NBA about six,
two of soccer about two. So the combined board's third key must be **estimated real minutes
remaining** = `fractionOfGameLeft × typicalBroadcastMinutes`, measured per league. Only college
basketball's ratio is known (122 real minutes for 40 of play). With no prominence weight this
tiebreak carries the whole ordering inside a band, so it is now a required measurement rather
than a refinement.

---

## 6. The four engine families

Not every sport fits one curve. Three of these four share the band output, so the sort and the
rendering stay identical.

### Family 1 — clock + continuous margin
Football, basketball, hockey, soccer, lacrosse, AFL. The curve in §5 as written.

Hockey and soccer need a **second signal** because margin saturates (39% and 63% of games
within one goal). Available and cheap:
- hockey: goalie pulled / empty net, power play, overtime, tie game late;
- soccer: minute elapsed, red cards, aggregate score in two-legged ties, and the moneyline
  win probability.

### Family 2 — outs and innings
MLB, college baseball, college softball. The same curve with `fractionOfGameLeft = outsLeft /
totalOuts` (27, or 21 for softball's 7 innings). Then add the thing that makes baseball
watchable and has no analogue elsewhere: **leverage**. `situation` carries `onFirst/onSecond/
onThird`, `outs`, `balls`, `strikes`. Bases loaded, two outs, bottom of the ninth, down one is
the peak state in the sport and the margin alone cannot see it.

Softball also needs the **run rule** (8 after 5): a blowout ends early, so "blowout watch"
means "the run rule is about to end this."

Baseball is the sport that most forces the admission that watchability ≠ closeness — a
no-hitter in the 8th is a must-watch at any margin, and it needs its own tag.

### Family 3 — nested sets
Tennis and volleyball. Score is match → set → point, so "margin" is a distance-to-victory, not
a number. One model serves both:

```
setsNeeded(leader), setsNeeded(trailer), currentSetMargin, currentSetProgress
```

- band 1: a deciding set in progress, or a set-level tiebreak, or both sides one set from the
  match;
- band 2: one set down and competitive in the current set;
- band 3: one set down and being run off the court;
- band 4: straight-sets rout.

Volleyball is the cheaper of the two to build — `score` is sets, `linescores` are points per set
with a `winner` flag, all in the normal scoreboard feed. Tennis needs the
tournament → groupings → match path and its live shape is still unverified.

### Family 4 — leaderboard
Golf, and racing for free afterwards. Not head-to-head, so:

- **one card per tournament**, not per player;
- `margin` = strokes between the leader and the chasers (or the spread of the top 5);
- `reach` ≈ `holesLeft / 3 + 1` — roughly one stroke recoverable per three holes;
- plus a **stage weight**, because closeness means nothing on Thursday morning: Sunday back nine
  ≫ R3 ≫ R1. The honest version is that golf only earns a place on the board during R3/R4;
- plus **prestige**, and `event.major` is already in the feed.

---

## 7. Open decisions

**Settled**

- **Pure equal footing** (2026-12-01) — no per-league prominence weight. See §5b.

**Still open**

1. **How to give band 1 an internal order in soccer and hockey** — per-league band cuts, live
   win probability, or sport-specific urgency signals. Required by the equal-footing decision
   (§5b), not optional.
2. **How many leagues in the v1 dropdown?** Every Tier A league is now calibratable: WNBA was
   the last blocker and its 2026 season is measured.
3. **Do golf and tennis ship in v1?** They need two engines nothing else uses and tennis's live
   shape is still unverified. Probably v2.
4. **Slate-size asymmetry.** Equal footing equalizes *bands*, not *game counts*. On a February
   Tuesday, NCAAM plays 100+ games and the NBA 8, so even with identical band distributions the
   combined board is numerically mostly college basketball. Options: cap the number of cards per
   league per band, lean on the conference/division filters, or accept it.
5. **Do the pro leagues get conference/division chips at all?** 30 NBA teams and ~8 games a
   night may not need filtering. Carried over unanswered from the basketball handoff.
6. **Does the existing college football app get retired into this one?**
7. **Free, paid, or ad-supported** — decides how hard the ESPN licensing question bites.

## 8. Still unverified

- Tennis live match shape — no ATP/WTA tournament was in progress on 2026-12-01, so `groupings`
  came back empty.
- Whether `situation` exists live, and what it carries, for hockey, soccer, baseball and
  volleyball. Only basketball and football have been checked against live games.
- Whether ESPN's live win probability (`situation.lastPlay.probability`) exists outside
  basketball. The equal-footing fix leans on it, so check early.
- Real-time-to-game-time ratio per league. Only college basketball's 122/40 is measured, and
  the combined-board tiebreak now depends on all of them.
- PWHL (n=29) and PLL (n=27) margin distributions are too thin to calibrate on.
- Instantaneous band share measured in **real time** off score timelines. Everything in §5b is
  the share of *final* margins, which is a good proxy for the endgame but not the same number.
  The basketball handoff is emphatic that only the real-time board share decides whether a
  colour is wallpaper, and that game-clock sampling has already produced one wrong answer.
