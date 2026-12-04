# QBB multi-sport — build handoff

**Written 2026-12-01, end of the design session.** Give this file to the build session as its
starting context, along with the two originals (`Multi-League-Football-Handoff.md`,
`QBB-Hoops-MultiLeague-Handoff.md`) which remain the source of truth for the engine internals,
the ESPN quirks and the App Store work.

Nothing has been built yet. Every decision below is settled; §7 is what is deliberately left open.

---

## 1. What this is

**QBB / Quad Box Buddy** — one scoreboard app across every televised league that re-sorts the
slate by how worth watching each game is. The name refers to watching four games at once on a
YouTube TV quad box, which is the whole point: the app tells you what to turn on.

Companion files, all in `upset-alert/notes/`:

| File | What is in it |
|---|---|
| `QBB-multisport-design.md` | Verified league catalog with ESPN slugs, per-sport data findings, measured margin distributions for ~20 leagues, the σ framework, the four engine families |
| `QBB-tiers.xlsx` | The tier matrix (live, formula-driven off a Config sheet), basketball's reach curve, measured tier frequencies, notes |
| This file | Decisions, scope, build order |

---

## 2. Settled decisions

| Decision | Answer |
|---|---|
| **Repo** | **A new repo and folder.** `upset-alert` keeps running untouched for its home-screen users. Both apps stay live. Suggested: `~/Documents/Claude/qbb`, repo `zcogginwps/qbb` (`qbb-ncaam` is taken). |
| **v1 leagues** | **All 11 Tier A** — NFL, NCAAF, NBA, NCAAM, NCAAW, WNBA, NHL, MLB, MLS, Premier League, Champions League. |
| **v1 scope** | **Tiers and ordering only.** No alert/watch colour layer in v1. |
| **Combined board ordering** | **Pure equal footing.** No per-league prominence or interest weight. |
| **Tiers** | Simple scoring-unit tiers, basketball excepted — see §4. |
| **Tier 1 asymmetry** | Accepted. Football and basketball Tier 1 include a one-score lead; the tie-rule sports keep Tier 1 for a level game. Football and basketball are **not** getting a tie tier. |
| **Conference filters in combined mode** | Per-league and independent — see §3. The chip sets and their defaults are already settled — see §4b. |
| **Golf, Olympics** | Deferred. ESPN has no Olympics feed at all. |
| **Architecture** | Static HTML + CSS + vanilla JS. No build step, no framework, no server. Port from `qbb-ncaam`, which both handoffs call the reference implementation. |

---

## 3. The UI spec

### Settings button

A settings entry point in the header, holding two things:

1. **Leagues** — every supported league with a checkbox. Checking a league makes it available in
   the main view's dropdown; unchecked leagues disappear from the app entirely.
2. **Favorite teams** — moved here, out of the header where both existing apps keep it.

### League dropdown (main view)

- Lists only the leagues checked in Settings.
- Includes a **Favorites** entry.
- At the very top: a **"Combine Selected Leagues"** checkbox.
  - **Unchecked (default):** single-select. One league at a time, a plain picker.
  - **Checked:** a checkbox appears beside every league name; any number can be selected, and all
    of them render into one board.
- Switching leagues keeps the layout identical. Only the conference/division chips change to that
  league's own conferences or divisions.

### Conference / division filters

Single-league mode: the chips are that league's own conferences or divisions, as today.

Combined mode: an **expandable section, collapsed by default**. Expanded, it is a **single
scrollable list with a heading per selected league and that league's conferences underneath it**,
so it is visually obvious that a conference only affects the league it sits under.

**Filters are per-league and independent.** Zane's own example, which is the test case to build
against: *SEC basketball only, but all of college football* — narrowing NCAAM to the SEC must
leave NCAAF showing everything.

### Ordering

`starred → tier → estimated real minutes remaining → margin`, within the existing three sections
(Live → Upcoming → Final).

**Estimated real minutes remaining** is the cross-sport key, not game-clock time: two minutes of
NFL is roughly ten real minutes, two of NBA about six, two of soccer about two. Compute it as
`fraction of game left × typical broadcast minutes`, measured per league. Only college
basketball's ratio is known so far (122 real minutes for 40 of play).

This key matters more than usual because of the two settled decisions above: with no prominence
weight and a Tier 1 that means different things per sport, it carries the whole ordering inside
a tier.

### Carried over verbatim from the existing apps

Three-section layout. Starred games first inside every section. FLIP slide animation on reorder.
Pull-to-refresh below the sticky header. 15s polling while anything is live, 60s otherwise.
New games held at the bottom of Live for their first few minutes. Clock-unstable games keep
their position. Delayed/suspended games sink to the bottom. `?demo` mode — **build it early**,
almost all UI testing went through it. `bump.sh` + `version.json` self-update, navigating to
`?v=<build>` rather than `location.reload()`.

**The bucketing bug not to repeat:** the hold-at-bottom buckets run *before* the comparison
function, so anything bucketed bypasses the sort. A starred game once got parked at the bottom
and pinned there. Any new bucket must exempt favorites.

### localStorage

One app prefix plus a **per-league namespace** for anything league-scoped — filters, favorites,
peak leads, tier state. GitHub Pages serves every one of these apps from `zcogginwps.github.io`,
so they share an origin: football uses `ua_`, NCAAM uses `qbbm_`. Pick a third prefix and
namespace under it, or switching leagues reads the wrong league's state.

---

## 4. The tier scheme

Live version with editable inputs is in `QBB-tiers.xlsx`. As it stands:

| Tier | Football | Basketball | Hockey | Baseball | Soccer | Lacrosse | Volleyball | Tennis |
|---|---|---|---|---|---|---|---|---|
| 1 | Within 8 | A ≤ 1.0 | Tied | Within 2 | Tied | Within 2 | Tied | Tied |
| 2 | 9–16 | A ≤ 2.0 | 1 | 3–4 | 1 | 3–4 | 1 | 1 |
| 3 | 17–24 | A ≤ 3.2 | 2 | 5–6 | 2 | 5–6 | | |
| 4 | 25–32 | | 3 | 7–8 | 3 | 7–8 | 2+ | 2+ |
| 5 | 33–40 | A > 3.2 | 4 | 9–10 | 4 | 9–10 | | |
| 6 | 41+ | | 5+ | 11+ | 5+ | 11+ | | |

- A tier is **how many scoring units separate the teams**. One unit per tier for hockey, soccer,
  volleyball and tennis, which also give **a tie its own Tier 1**. Football is 8 points per tier
  ("one possession"); **baseball, softball and lacrosse are 2 per tier on the one-score rule, and
  their columns are deliberately identical** — one run per tier bottomed baseball out far too
  fast (47% of college baseball finals in the deepest tier, only 25.3% of the board reaching
  Tier 1; at two runs it is 68.4% for MLB).
- **Basketball is the one exception and keeps its calibrated reach curve** —
  `reach = MIN(MAX(total/7, 6), 10, 1.5 × minutesLeft + 2.5)`, `A = margin / reach`, cuts at
  1.0 / 2.0 / 3.2, a game inside 5 points always Tier 1, 10% band slack. Do not replace it with
  point ranges; that was proposed and rejected.
- Sports with fewer bands **push their deepest band down the shared 1–6 scale** rather than
  bottoming out early: basketball's 4th band sits in Tier 5 (no Tier 4), volleyball's and
  tennis's 3rd sits in Tier 4 (no Tier 3). So a blowout drops about as far whatever the sport.
- Config drives it all off three values per sport: **unit size**, **bands used**, **bottom tier
  slot**.

Measured tier frequencies are on the workbook's Tier Frequency sheet. In-game Tier 1 share now
clusters across sports without anyone forcing it: MLB 68.4%, NFL 65.3%, basketball 64.7%, NCAAF
60.2%, college baseball 57.5%, softball 56.2%, lacrosse 52.6%. Hockey (37.5%) and soccer sit
higher up their own scale — see §7.

---

## 4b. Conference filters already settled in the single-sport apps

**These were decided in `upset-alert` and `qbb-ncaam` and are not open questions.** This
section exists because the first build of the multi-sport app reinvented them — same idea,
different labels, and defaults that were wrong in a way that matters.

**College football** (`upset-alert/app.js`, `CONF_KEYS` / `DEFAULT_FILTERS`):

| chip | covers |
|---|---|
| SEC, Big Ten, Big 12, ACC | ids 8, 5, 4, 1 |
| Indep | id 18 — Notre Dame, deliberately not folded into G5 |
| G5 | American, CUSA, MAC, Mountain West, Pac-12, Sun Belt |
| FCS | the `group=81` standings tree |
| Div 2 | in no tree at all — D2, D3, NAIA |

**College basketball** (`qbb-ncaam/app.js`): SEC 23, Big Ten 7, Big 12 8, ACC 2, Big East 4,
then **Mid** for every other Division I conference. Div 2 was added for the multi-sport app at
Zane's request; the men's app has no such chip.

**The defaults matter as much as the chips.** Both apps start narrow and let the user opt in:

- football: `fav, top25, sec, b1g, b12, acc` — Power 4 and ranked games. G5, Independents,
  FCS and Div 2 all start **off**.
- basketball: `fav, top25` plus the five majors. Mid starts **off**; so does Div 2.

A full college slate is 70+ games, so starting with everything on is not a neutral choice.

**Every college league gets a Div 2 chip**, football and both basketballs today, and the Tier B
college sports (baseball, softball, hockey, volleyball, soccer, lacrosse) when they are added.
It costs nothing: the bucket is "in none of the standings trees", so it needs no extra request.
Verified live — 12 of 103 college football games on 2026-09-05 involved a Div 2 side, and both
basketball feeds carry a handful a night.

> Conference ids are per sport and they collide: football ACC=1 and SEC=8; basketball ACC=2,
> SEC=23, and 8 is the Big 12. Never share one map across sports.

---

## 5. ESPN data layer — the facts that shape the code

Full detail in `QBB-multisport-design.md` §2–§3. The ones that will bite:

- **Put every ESPN URL, field name and quirk behind ONE data-layer module from day one.** Both
  handoffs insist on this and the current app's scattered field access made two response changes
  a hunt.
- **College softball is served under `baseball/college-softball`**, not under any `softball` sport.
- **Football is week-based; everything else is date-based.** `calendarType` is `list` for football
  and the UEFA competitions, `day` for the rest. The registry must support both pickers.
- **`spread` is only a real point spread in football and basketball.** Hockey returns a fixed
  ±1.5 puck line, MLB ±1.5 run line, soccer ±0.5 goal line. `moneyLine` (plus `drawOdds` for
  soccer) and `overUnder` are present for every sport. Favoritism must come from the moneyline.
- **Odds vanish at kickoff/tip-off** in every league. Cache every line seen, keyed by game id, and
  backfill from the per-game endpoint. Prefer DraftKings, `provider.id === "100"`, and match on
  the provider id rather than taking `items[0]`.
- **`homeTeamOdds.favorite` is authoritative**; the sign of `spread` is not.
- **Soccer's clock counts UP** (`"90'+8'"`) and soccer has no `linescores` at all.
- **Baseball and softball have no clock** — `period` is the inning.
- **Volleyball `score` is sets won**; `linescores` are points per set with a `winner` flag.
- **Pro teams carry no `conferenceId`.** Build an id → division map once per league from
  `.../standings?level=3` and cache it. College football and basketball do carry it, but **the ids
  are per-sport and they collide** — college football ACC=1, SEC=8; college basketball ACC=2,
  SEC=23, and 8 is the Big 12; NFL 8 is the AFC. Never share one map across leagues.
- **`competition.conferenceCompetition`** is a reliable boolean for football and basketball, and
  absent for hockey, lacrosse and soccer. It is the right way to isolate conference play.
- **Season year does not match the calendar year.** On 2026-12-01 the NHL, MLB and NBA feeds all
  reported season 2027 while soccer and college football reported 2026.
- **MLB in December returns 16 scheduled 2027 events**, so "is this league in season" cannot be
  answered by counting events.
- **`eventsDate` is null for the pro leagues** — only college feeds return it. Fall back to the
  device date, and compare against it (ESPN hands back the *next* date with games on an empty day,
  which once made the NCAAM app label Nov 1 as "Today" when it was Oct 29).

---

## 6. Build order

1. Static shell and the **league registry** — every league-specific value in one config object,
   nothing else in the codebase naming a league. Do this first; retrofitting it is far worse.
2. The **single ESPN data-layer module** behind which every URL and field name lives.
3. Scoreboard rendering for one league, then the league switcher.
4. Week picker for football, date picker for everything else, both registry-driven.
5. **Namespaced localStorage from the very start.**
6. Settings panel — league checkboxes, then Favorite Teams moved in.
7. League dropdown with Favorites and the Combine Selected Leagues checkbox.
8. Conference/division filters: `conferenceId` for college, standings tree for the pros. Then the
   combined-mode scrollable list grouped under league headings, independent per league.
9. **`?demo` mode.**
10. Tiers from the Config values, then the three-section ordering with the real-minutes key.
11. PWA manifest, icons, `bump.sh` + `version.json`, pull-to-refresh.
12. Capacitor shell and a WidgetKit widget, once Xcode exists.

---

## 7. Deliberately open — not blocking v1

- **The within-tier discriminator for soccer and hockey.** Under equal footing they flood Tier 1:
  measured 55–69% for soccer and 42.6% for the NHL, against 17–27% for every continuous-margin
  sport. The cause is that one goal is the smallest non-zero margin there is, so no constant can
  subdivide it. Fixes, none of which is a prominence weight: per-league tier cuts, moneyline-implied
  win probability, ESPN's live win probability, or sport urgency signals (empty net and power play;
  minute elapsed and red cards). **Start with the moneyline** — it is verified present on every
  sport's odds payload today, while live win probability is confirmed only for basketball.
- **Reach constants for NBA, NCAAW, WNBA and G League.** The current ones are NCAAM's. Measured
  margin volatility says scale the NBA by about **1.19**, not the 1.5 a points-total comparison
  suggests — NBA and NCAAM conference play have nearly the same margin distribution despite the
  NBA scoring 50% more.
- **Slate-size asymmetry.** Equal footing equalizes tiers, not game counts. On a February Tuesday
  NCAAM plays 100+ games and the NBA 8, so the combined board is numerically mostly college
  basketball even with matched tier distributions. Options: cap cards per league per tier, lean on
  the filters, or accept it.
- **Real-time-to-game-time ratio per league.** Only college basketball's 122/40 is measured, and
  the combined sort depends on all of them.
- **Alerts and watches** — the whole colour layer, out of v1 by decision.
- **Golf and the Olympics** — deferred; golf needs the leaderboard engine, the Olympics need a
  non-ESPN source.
- **Tennis's live match shape is unverified.** The event is a tournament with a `groupings` array
  and no tournament was in progress on 2026-12-01.

---

## 8. Assumptions I am making unless told otherwise

Small enough to just pick, listed so they are easy to overrule:

1. **On first open:** all 11 leagues checked, Combine unchecked, NFL selected. Last selection
   remembered after that.
2. **The Favorites entry** shows favorite teams' games across all *checked* leagues regardless of
   combine mode, and starred games still sort first within their section as they do today.
3. **Every league gets conference/division chips**, pros included, since the spec says the chips
   change to the relevant divisions for that league. (The basketball handoff wondered whether 30
   NBA teams need filtering at all; the spec answers it.)
4. **Repo and folder** `qbb` as above.
5. **Port from `qbb-ncaam`**, taking the poll picker and `APP-STORE.md` from `upset-alert`.

---

## 9. How Zane works

From the original handoffs, still current:

- Iterates visually in small steps, decisive once he sees something.
- **He cannot see screenshots taken in the Browser pane** — those are visible only to the
  assistant. Render to a PNG and send it as a file.
- Reports bugs with phone screenshots and screen recordings. `ffmpeg` is installed; extract frames
  and tile them to see animation problems.
- Prefers "I checked X and disproved my own theory Y" over asserted causes. **State what was
  actually verified.**
- Asks for Remote Control + keep-awake at the start of a session so he can steer from his phone.
- Give **numbered steps** for anything he has to run himself. He will not paste secrets into chat.
- **`git commit -m` breaks on quotes and parentheses in this shell** — write the message to a file
  and use `git commit -F`.
- `python3 -m http.server` crashes in the sandbox; use `scripts/serve.py`, which chdirs first and
  sends no-cache headers.
- `openpyxl` was not installed on this Mac and had to be `pip install --user`ed. LibreOffice is
  absent and the xlsx skill's `recalc.py` needs Python 3.10+ while the system has 3.9, so Excel
  formulas cannot be verified locally — cached values have to be written in by hand.
