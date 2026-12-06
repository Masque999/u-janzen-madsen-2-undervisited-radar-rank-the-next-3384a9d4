# Undervisited Radar: Rank the Next Roblox Breakout

![competition](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)
![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Masque999/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/rank.svg)
![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Masque999/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/reward.svg)

An offline Python program that reads one Roblox game snapshot and ranks the
under-25,000-visit games most likely to pass 100,000 visits within 30 days.
It fits a log-linear growth trend per game, cuts one-day spikes that fade,
adjusts the growth rate by favorites share and session length, projects
30 days forward, and picks the list length (and the empty list on a
no-breakout week) from the platform drift of established games.

## Run

```sh
python3 main.py
```

The program finds the single `*.in` file under `/input`, reads the snapshot,
and writes `{"ranked": [...]}` to `/output/<same id>.out`. Standard library
only; no network, no randomness, deterministic output.

## Links

- Competition: https://make.fun/competitions/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4
- Join make.fun with referral code `kr91926z`: https://make.fun/?ref=kr91926z
