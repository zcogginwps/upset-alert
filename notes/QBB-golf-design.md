# Golf in QBB — design notes

Written 2026-12-03, against ESPN data for the complete 2026 PGA and LPGA seasons.
Everything numeric here is measured, not estimated. Scripts in the session scratchpad;
the method is reproducible from the endpoints listed below.

## What ESPN gives us

| Tour | slug | works | 2026 events |
|---|---|---|---|
| PGA Tour | `golf/pga` | yes | 49 |
| LPGA | `golf/lpga` | yes | 32 |
| DP World | `golf/eur` | yes | — |
| PGA Tour Champions | `golf/champions-tour` | yes | — |
| Korn Ferry | `golf/ntw` | yes | — |
| ~~Web.com~~ | `golf/web.com` | **400** | dead slug, use `ntw` |

One `scoreboard` call returns the **entire field with every hole of every round already
played**. A 156-player field is one request, no follow-up. Shape:

- `events[].competitions[0].competitors[]` — one per player, `order` is leaderboard position
- `.score` — to-par total as a string, `"-7"`
- `.athlete.displayName` / `.shortName` / `.flag` (country flag image, no headshot)
- `.linescores[]` — one per round; `.displayValue` is that round's to-par, and its own
  nested `.linescores[]` is the 18 holes, each with `scoreType.displayValue` = `"-1"`, `"E"`, `"+1"`
- `competitions[0].status.type.detail` — `"Round 1 - Play Complete"`

Three things worth knowing before building:

1. **There is no `thru` field.** A round in progress has fewer than 18 entries in its hole
   array, so `thru` = `linescores[round].linescores.length`. A round not yet started is
   present but empty (`{"period": 2}`). This is reliable and it is the only way to get it.
2. **`leagues[0].calendar`** lists every event of the season with id, label, start and end
   dates. That is the "no event on right now, here is what's next" answer, free, in a
   payload we already have.
3. **Payloads are large** — 441 KB for a Korn Ferry event, 161 KB for DP World. Fine for one
   tour, but combined mode pulling five of them is about a megabyte per refresh. Worth a
   lighter touch: golf only needs re-fetching every few minutes, not every 30 seconds.

Networks come through normally (`NBC/Golf Chnl/Peacock`), so the TV filter needs nothing new.
There are no odds on these payloads, which the registry's existing `pricing: 'none'` already
covers.

## Tiers — the proposal, measured

Zane's proposal: Tier 1 is within 6 strokes until hole 14 of the final round, then 5, 4, 3,
2 as the holes run out; every tier above that is 3 more strokes. Margin is 1st vs 2nd only.

That collapses to a tidy formula — **threshold = min(6, 2 + holesLeft)** — and the *shape* is
right. It is the same idea as the basketball reach curve: what counts as close should shrink
as the chances to change it run out.

The scale is wrong, by roughly a factor of three. Golf margins are far smaller than they feel.

**3,096 tournament-moments** (every hole of every round of 68 completed four-round events):

| Scheme | T1 | T2 | T3 | T4 | T5 | T6 |
|---|---|---|---|---|---|---|
| Proposal: `min(6, 2+left)`, +3/tier | **98.0%** | 1.8% | 0.2% | 0.0% | 0.0% | 0.0% |
| `min(3, left//6)`, +1/tier | 81.0% | 7.6% | 4.4% | 3.2% | 1.9% | 1.9% |
| `min(2, left//9)`, +1/tier | 73.7% | 10.7% | 6.2% | 3.6% | 2.9% | 3.0% |
| **Tie rule: level = T1, +1 stroke per tier** | **33.2%** | 34.3% | 14.8% | 6.7% | 4.4% | 6.6% |

For comparison, the figures already measured for the other sports: 17–27% in band 1 for every
continuous-margin sport, 42.6% NHL, 55–69% soccer.

The reason is the distribution. Pooling every hole of every final round:

| margin | share | cumulative |
|---|---|---|
| tied | 25.7% | 25.7% |
| 1 | 32.9% | 58.6% |
| 2 | 19.3% | 78.0% |
| 3 | 7.7% | 85.7% |
| 4 | 5.2% | 90.9% |
| 5 | 2.8% | 93.7% |
| 6 | 3.9% | 97.5% |
| 7+ | 2.5% | 100% |

The median lead is **one stroke** at essentially every point in a tournament — after round 1,
after round 3, and on the 18th hole. A six-stroke threshold swallows 97.5% of all golf that
has ever been played. Tiers 3 through 6 would never fire once.

### Decided: two strokes per tier, Tier 1 is within two

The reasoning, and it is the right reasoning: on the last hole one stroke is very possible,
two is unlikely but plausible, three is effectively impossible — and if two *does* get
closed, that is a playoff, which is Tier 1 anyway. So the boundary is drawn where the
tournament stops being winnable from second place.

| | T1 | T2 | T3 | T4 | T5 | T6 |
|---|---|---|---|---|---|---|
| **2 strokes/tier, T1 = within 2** | **82.4%** | 11.1% | 5.2% | 1.4% | 0.0% | 0.0% |
| 1 stroke/tier (considered, rejected) | 33.2% | 34.3% | 14.8% | 6.7% | 4.4% | 6.6% |

Golf sits in Tier 1 most of the time and that is accepted deliberately: **a tournament is one
card, not a sport full of them.** The flood argument that applies to soccer, where every
level game in six leagues piles into Tier 1 at once, does not apply to a board that has one
golf card on it. Equal footing is about not weighting leagues by prominence, not about
forcing every sport to the same tier histogram.

By stage, so the Sunday behaviour is on the record:

| | T1 | T2 | T3 | T4 |
|---|---|---|---|---|
| rounds 1–3 | 85.2% | 10.0% | 4.1% | 0.7% |
| Sunday front nine | 77.8% | 10.1% | 10.3% | 1.8% |
| Sunday back nine | 69.8% | 18.9% | 6.7% | 4.7% |

The cross-sport sort key does the rest: on Thursday a tournament has some thirty broadcast
hours left and sorts to the bottom of Tier 1, on Sunday's back nine about one and sorts to
the top. Tier says "this is live", real-minutes-remaining says "and it is nearly over".

**Tiers 5 and 6 never fire.** The margin never exceeded 8 strokes anywhere in 2026, so the
deepest band golf can reach is Tier 4. Worth considering `bottomSlot: 6` on the 7+ band, the
same move already made for volleyball and tennis (2+ at Tier 4) and basketball (deepest band
at Tier 5), so a runaway tournament drops as far down the shared scale as a 40-point football
game does. It affects 1.4% of moments either way.

**On the two-stroke claim, the data cannot confirm or deny it.** Standing on the 18th tee
across the events with complete hole-by-hole data: a one-stroke lead was lost 15.4% of the
time (n=13), a two-stroke lead never (n=13). Thirteen cases is not evidence. The golf
reasoning is the better guide here than the sample.

### Open question the proposal does not settle: whose holes?

Players are spread across the course. The leader can be thru 11 while second place is thru
16, so "hole 14 of the final round" is ambiguous. If any clock term is ever added, the rule
should be **holes left = the greater of the top two's remaining**, since the player with more
golf still to play governs how much can still change. Under the tie-rule recommendation this
does not come up at all, which is one more argument for it.

## Favoriting players — is there a natural cutoff?

**No clean pro/amateur line exists**, and chasing one would be a mistake: amateurs play real
fields and occasionally contend, and a "pros only" rule would drop exactly the player someone
wants to follow for the week.

Measured, 2026:

| | distinct players in a field | ≥3 events | ≥5 | ≥10 | ≥20 |
|---|---|---|---|---|---|
| PGA | 632 | 339 | 250 | 206 | 168 |
| LPGA | 474 | 230 | 191 | 151 | 76 |

So "everyone who teed it up" is 600+ per tour, which is too many to scroll, and any fixed
number (top 200) is arbitrary.

The better answer is to not pick a number. The tour's own season standings —
FedExCup, Race to CME Globe — is a ranked list of roughly the tour membership, and it comes
from `site.web.api.espn.com/apis/v2/sports/golf/{tour}/standings`, the **same endpoint and the
same seam the app already uses to build conference chips**. So:

> **Favorites list = the tour's season standings, in rank order, plus every player in the
> current field, searchable.**

The standings give the ~200 names worth having as a browsable list; the current field union
means a player who just shot 63 on Thursday can be starred that afternoon even if he has no
status; and search means the list length stops mattering. Nothing arbitrary, nothing to
maintain, no new data source.

## Deferred, deliberately

- **Match play** — Ryder Cup, Presidents Cup, Solheim, and the match-play events. Different
  data shape (holes up, not strokes), different tier rule, a handful of weeks a year.
- **Pre-tournament "projected top 10."** The calendar gives the next event and its dates for
  free, but ESPN publishes no projected field or odds on these payloads. The honest substitute
  is the top of the season standings, labelled as such — not a projection.
- **Cut line.** Favorites who miss the cut should read `MC` rather than silently vanish from
  the card on Saturday.

## Where this stands (end of 2026-12-03)

Built and live as **build 7**: PGA, LPGA and DP World, leaderboard cards, two strokes per tier,
per-player stars, "Between rounds", ties extended at the cut.

**Open, in priority order:**

1. **Zane reported a golf card "still says upcoming"** and went to bed before we could pin it
   down. Either he was on a cached build (7 had just shipped) or — more likely — he means the
   shared `<h2>Upcoming</h2>` section heading, which was never changed: only the card's own
   status line reads "Between rounds". Ask him before touching anything.
2. **Match play.** Ryder Cup, Presidents Cup, Solheim and the match-play events are holes up,
   not strokes, so they need their own tier rule. A handful of weeks a year.
3. **Missed cut.** `parsePlayer` already reads MC/WD/DQ out of the competitor status, but no
   live payload has carried one yet, so the format is unconfirmed.
4. **DP World data lag — watch this.** On 2026-12-04 at 05:30 UTC ESPN still reported the
   Australian Open as "Round 1 - Play Complete" while it was 4:30pm Friday in Sydney and round
   2 had been underway for hours. If that tour is reliably a round behind, the card is stale
   more often than it is right, and keeping the tour may not be worth it.
5. **Korn Ferry (`ntw`) and PGA Tour Champions (`champions-tour`)** both return good data.
   Offered and declined for now; adding either is a one-line registry entry.
