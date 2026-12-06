# QBB — where things stand, end of 2026-12-05

Builds 8 through 16 shipped today. All pushed, both repos clean, `version.json` says 16.

## Next up

**Dial in the TV services.** Zane's words, nothing more specific yet — ask what is off before
changing anything. The system as it stands: fifteen groups expanding into 61 services, each
group's checkbox ticking all of its children and a half-check meaning some. Matching lives in
`NETWORK_RULES` in `espn.js`, ordered, first match wins; the groups and labels are
`TV_GROUPS` in `leagues.js`. Every one of the 120 distinct network strings ESPN returns across
the fourteen leagues routes to a real service, verified, and `otherstream` is on by default so
nothing unrecognised can silently hide a game.

Likely candidates for what he means, in case it helps frame the question: the team-app bucket
is grouped by league rather than by team (22 real services collapsed into 4), the RSN list is
15 named plus a catch-all and he may only care about his own, and the Spanish-language and
local-station buckets lump a lot together.

## Shipped today

| Build | What |
|---|---|
| 8 | Sort by fraction of game elapsed; two-level TV settings; rankings picker; Div 2 |
| 9 | Actually fetch Division II games; FCS/D2 rank tag matched to the old app |
| 10 | Top 25 chip means the real top 25, not the FCS poll |
| 11 | Poll list completed; stop borrowing ranks between polls |
| 12 | Only offer rankings the device can fetch itself |
| 13 | Possession dot |
| 14 | The twelve alerts and watches |
| 15 | `?demo=alerts` |
| 16 | Date picker no longer jumps when combined mode changes |

## Still open, not started

- **Match play** — Ryder Cup and friends are holes up, not strokes; own tier rule.
- **Missed cut** — `parsePlayer` reads MC/WD/DQ but no live payload has carried one, so the
  format is unconfirmed.
- **Baseball's Late Close Game** — the bases diamond is verified structurally and by eye, but
  has never met a live game. No MLB until spring.
- **DP World data lag** — on 2026-12-04 ESPN still said "Round 1 - Play Complete" while it was
  mid-afternoon Friday in Sydney. Worth a few weeks of watching; if that tour is reliably a
  round behind, it may not be worth carrying.
- **Blowout win in golf** fires on a plain 6-stroke margin, with no line to beat. Every other
  sport tests the margin *and* beating the number.
- **Korn Ferry (`ntw`) and PGA Tour Champions** both return good data. Offered, declined.
- **The college football app's ratings job is broken.** Last success 2026-11-24; the three runs
  after it skipped or stopped, and `polls/ratings.json` is frozen at 2026-11-23. That app is
  serving stale SP+/FPI/SRS/Elo right now. QBB no longer depends on it, but upset-alert does.
