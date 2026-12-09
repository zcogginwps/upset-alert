# QBB without ESPN — a plan

> **Status: BACKUP ONLY.** Zane's call, 2026-12-08 — QBB ships on ESPN and this sits on the
> shelf. Three things would take it off the shelf: Apple invoking guideline 5.2.2 and asking
> for written authorization, a takedown, or ESPN closing the endpoint. Nothing here is work to
> start now.

Written 2026-12-08. The question: if QBB goes on the App Store and stops using ESPN's
undocumented endpoints, what should it actually be?

The approach is to cut sports hard and license what is left. The decisions below are measured
against real ESPN responses rather than assumed, because the seasonal shape of each sport is
the whole problem.

---

## 1. The third sport is baseball, and it is not close

Football and basketball are settled. The open question was baseball or soccer. Counting real
games on a Saturday and a Wednesday in each month of 2026:

| Month | Football | Basketball | Baseball | Soccer |
|---|---|---|---|---|
| Jan | 2 / 0 | 286 / 112 | 0 / 0 | 12 / 9 |
| Feb | 0 / 0 | 263 / 109 | 290 / 46 | 16 / 7 |
| Mar | 0 / 0 | 46 / 25 | 181 / 82 | 37 / 4 |
| Apr | 1 / 0 | 0 / 2 | 157 / 65 | 32 / 2 |
| May | 2 / 0 | 6 / 5 | 138 / 16 | 32 / 21 |
| Jun | 1 / 0 | 5 / 6 | 17 / 17 | 0 / 0 |
| Jul | 0 / 0 | 3 / 3 | 16 / 0 | 2 / 2 |
| Aug | 0 / 0 | 3 / 3 | 15 / 15 | 4 / 0 |
| Sep | 125 / 0 | 0 / 0 | 15 / 15 | 40 / 5 |
| Oct | 94 / 2 | 7 / 7 | 1 / 1 | 37 / 24 |
| Nov | 117 / 2 | 139 / 155 | 0 / 0 | 1 / 0 |
| Dec | 14 / 0 | 192 / 102 | 0 / 0 | 26 / 10 |

**Football plus basketball alone leaves five dead months.** Not thin — dead. On 11 April 2026
the NFL, college football, the NBA, college basketball, the WNBA and the G League had **zero
games between them**. May through August runs 3 to 6 games a day, all of it WNBA.

Note the registry's own `inSeason()` reports "no gaps" for this pair. It is wrong in the way
that matters: a sport being technically in season is not the same as a board with anything on
it.

**Baseball fills exactly that window and soccer does not.** MLB alone plays 15 to 17 games
*every day* from March to September. Soccer in that same gap: June 0, July 2, August 4,
because the European leagues are off from May to August. Soccer is steady but modest all year
(12-40 a day) and is absent precisely when it would be needed.

There is a second reason beyond the calendar. "Fifteen games start at seven o'clock, which do
I turn on" is the clearest statement of QBB's problem that exists, and it is baseball's
nightly default. Football has it once a week and basketball for four months.

So: **football, basketball, baseball.**

---

## 2. The real gating question is college, not which sports

Of those three sports, a mainstream commercial feed would likely carry NFL, college football
(FBS), NBA, men's and women's college basketball, the WNBA and MLB. Probably lost even inside
the three sports kept:

- **FCS and Division II football** — the D2 chip exists because a Harding game could not be
  found anywhere, which is where this whole thread started
- **College baseball and softball** — and these are not a rounding error: 150 and 140 games on
  a single February Saturday, against MLB's zero that day
- **UFL** and the **G League**

**Verify college coverage before spending anything.** College football on a Saturday is 125
simultaneous games, and March Madness is the single best "which one do I watch" moment in
American sport. Those two are the reason the app exists — it grew out of a college football
app. A feed that covers the NFL and the NBA beautifully but treats college as an afterthought
buys an app with no reason to be opened. This is a question to settle with a sales rep and a
trial key, not from a pricing page.

---

## 3. What it costs

API-Sports charges **per sport**, roughly $15-35/month each, so three sports is
**$540-1,260/year**. Against a $99 Apple fee, that is five to twelve times the cost the cut
was meant to contain. Sportradar and Genius Sports are sales-gated and higher.

Breaking even then needs roughly $640-1,360 a year, which at banner rates is 200-450 daily
users, or 25-45 affiliate conversions. That is a small business, not a hobby that pays for
itself.

**And it does not solve the logos.** Team marks are never included in a data licence; they
need clearing with the leagues and clubs separately. That work is identical on every path.

---

## 4. Staging it, so the spend is never speculative

One sport at a time, each proving itself before the next:

1. **Football only**, launched in August before the season. One subscription, $180-420/year,
   and the peak use case — a college Saturday — on day one. The app is dead seven months of
   the year, which is survivable for a first season and tells you whether anyone wants it.
2. **Add basketball** in November. Extends the live window to January through March and picks
   up March Madness.
3. **Add baseball** in February. Completes the calendar.

Stop after any step that does not pay for itself.

---

## 5. The comparison, stated plainly

| | On ESPN | Off ESPN |
|---|---|---|
| Leagues | 39 | ~7, maybe fewer |
| Sports | 9 | 3 |
| Data cost | $0 | $540-1,260/year |
| Total cost | $99/year | $640-1,360/year |
| Logo problem | yes | **yes, unchanged** |
| Guideline 5.2.2 | unanswerable | answered |
| ESPN closing the endpoint | real risk | gone |

The honest reading: going off ESPN buys exactly one thing, an answer to 5.2.2 and the removal
of the endpoint risk, and it costs the app two thirds of its leagues and ten times its budget.

That may still be the right trade for a public listing, because 5.2.2 is a question Apple can
ask and there is no good answer to it. But it should be made with the price on the table, and
the price is the app QBB currently is.
