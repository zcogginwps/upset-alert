# QBB — 2026-12-07: the rest of the leagues

Build 21. QBB went from 14 leagues to **39**, across nine sports instead of six.

## What Zane chose

Asked to "input the rest of the leagues we had discussed", and to confirm the list first. From
the three questions put to him:

- **Soccer trimmed** to the big ones (Europa, Conference, the top five European leagues, NWSL,
  both NCAA), and **non-US leagues skipped for every other sport**. That dropped Liga MX, the
  EFL Championship, the FA and EFL Cups, the Nations League, Eredivisie, Primeira Liga, the
  Scottish Premiership, the Saudi Pro League, Copa Libertadores, the NBL and the AFL.
- **Volleyball yes, AFL no.**
- **Tennis built now**, racing and UFC left out.

USL Championship is the one borderline call — a US league but second-division, so the soccer
trim dropped it. Flagged to him; he did not ask for it back.

## What was measured rather than assumed

| Thing | Measurement | Result |
|---|---|---|
| Lacrosse tier unit | 2026 final margins: men's college sd 4.42 (n=569), women's 5.03 (n=1,156), PLL 3.32 (n=43) against MLB's 3.00 at unit 2 | 3 goals in college, 2 in the PLL. The design doc's "two, like baseball" was wrong. |
| Volleyball blowout | 45% of 4,561 NCAA women's matches are 3-0 | A sweep is not enough; every set also won by 7+, which is 5.9% |
| Volleyball comeback | lost the first two sets and won | 3.3% |
| Tennis blowout | 1,881 ATP and WTA matches, four 2026 Grand Slam days | every set by 4+ games = 5.5%; 5 gave 1.2% and 3 gave 16.5% |
| Tennis comeback | two sets down and won | 0.9% — rarer than volleyball, correctly, since most tennis is best of three |
| Blowout thresholds for the nine unpriced leagues | 95th percentile of each league's own 2026 margins | 2.5–9.1% across all of them, vs 34.5% for women's lacrosse at the sport's default |

## The three bugs this turned up

1. **`odds: [null]`** from the European soccer feeds threw inside `pickOddsItem` and failed the
   whole league's fetch. La Liga, Serie A, the Bundesliga, Ligue 1 and women's college soccer
   returned nothing at all until it was filtered.
2. **`dates=` filters tennis by EVENT**, so asking for one day of the US Open returned every
   match of the fortnight — 190 across fifteen days. Filtered per match afterwards.
3. **Blowout win was dead** in every unpriced league, the same shape as the golf bug on
   2026-12-05: the test needs a line, those leagues have none, so it returned false forever.

## Left open, deliberately

- ~~Women's college basketball's blowout win~~ — **resolved the same day.** Zane turned it on.
  The 57-point figure first quoted was from a three-week November sample and was wrong for the
  season: non-conference play averages a 21.8-point margin against conference play's 13.8. Over
  the whole 2026 season (n=5,141) the p95 is 46, and 57 would have fired on 2.2%. Shipped at
  **45**, which is 5.4%. Lesson for the other thresholds: they are full-season figures, and a
  three-week sample of a college sport is not one.
- **A Grand Slam day is a lot of cards.** Round one of the US Open is 64 men's singles matches
  and they are all real. The draw chips and the TV filter are what cut it down; no round filter
  was added.
- **Missed-cut format** in golf is still unconfirmed — no live payload has carried one.
- **Baseball's Late Close Game** bases diamond has still never met a live game.

## Later the same day: two follow-ups

**Blowout win turned on for women's college basketball**, at 45 points rather than the 57
first quoted. That 57 came from a three-week November sample; non-conference play averages a
21.8-point margin against conference play's 13.8. Full 2026 season, n=5,141: p95 is 46, and 57
would have fired on 2.2%. Forty-five is 6.6%. The same sampling error had reached three of the
morning's thresholds, which were re-measured over full seasons — the G League moved 35 to 30,
and both college hockey leagues held. Build 22.

**Basketball's reach divisor anchored to the NCAAM app's 7.** Zane asked whether the reach
curve was only shrinking as a game went on, or whether it was the hump he designed. It is the
hump, and both his test cases already behaved — up ten after two minutes is Tier 2, up nine at
half time is Tier 1 — but reading `qbb-ncaam/app.js` found that five of the six reach constants
were reproduced exactly by the sd scaling and `div` was not: 7.40 against the original's 7.

`div` controls how fast reach GROWS early, which is the rising side of the hump, so the app was
tighter than the original through the eleventh to nineteenth minute (Tier 1 limit of 7 points
at minute 16 rather than 8). Anchored on CAP_AT_FRACTION = 70/148, the original's own meaning.
NCAAM now reproduces all six constants exactly. Build 23.

That is the fourth time reading the old app first would have saved a correction. The rule holds.

## The biggest thing still open

Soccer and hockey **flood Tier 1** under equal footing — 55-69% and 42.6%, against 17-27% for
every continuous-margin sport — because a tie is the smallest margin there is and nothing
orders tied games against each other. This expansion made it four times bigger: twelve soccer
leagues and four hockey, where there were three and one. The intended fix is a within-tier
discriminator from the moneyline-implied probability, but **none of the leagues added today is
priced**, so those need something else again.

## End of night: hockey and soccer off by default

Zane's call. He is **not worried about the Tier 1 flood** — it only bites somebody who turns
those leagues on — so the fix is for the default not to walk into it rather than to solve it.

A fresh install now starts on ten: NFL, college football, NBA, men's and women's college
basketball, WNBA, MLB and the three golf tours.

The part worth remembering is what happens to an install that already exists. Changing
`LEAGUE_DEFAULT` alone changes nothing for anybody running the app, because their list is
saved; overwriting a saved list throws away a real choice. So a saved list that matches the
PREVIOUS default exactly — which means nobody ever touched it — follows the default forward,
and one that differs by a single league is left alone. Versioned under `leagues_v`, and any
save from Settings opts out permanently. All three paths verified. Build 24.

## And the App Store direction changed

**Not push notifications — a home screen widget showing the top 5 games.** That settles more
than it looks: a WidgetKit extension cannot run a web view, so the tier rules and the ordering
have to exist in Swift and be shared through an App Group. A wrapped web view was already a
guideline 4.2 risk; this removes it as an option, and it removes the server that push would
have needed.

The constraint to put to him first: **a widget is not live.** WidgetKit refreshes on a daily
budget, roughly every 15-30 minutes, which sits awkwardly with an app whose premise is what is
worth watching *right now*. Live Activities do update in near-real-time but cover one ongoing
event, not a list. Decide what a stale top 5 should look like before building it.

The ESPN data licence is still the thing to settle before any of it.
