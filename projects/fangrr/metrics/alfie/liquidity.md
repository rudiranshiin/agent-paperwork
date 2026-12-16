# Alfie by Fangrr | Liquidity, Peak Days and Windows

Alfie liquidity is confirmed-available men per cluster, per day, per window. Registered users do not count.

## Peak days

Launch peak: **Friday and Saturday, Evening 17:00 to 22:00 and Late 22:00 to 02:00**, Clapham & Battersea. Day and Planned demand is captured first, served when pool is thick.

## Window heatmap concept

Fill with confirmed-available count. Colour rule proposed: red under 10, amber 10 to 14, green 15 plus. Illustrative warning from planning: fewer than about 15 confirmed men Friday 22:00 in a cluster will feel empty.

| Window | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---:|---:|---:|---:|---:|---:|---:|
| Day 11:00 to 15:00 |  |  |  |  |  |  |  |
| Evening 17:00 to 22:00 |  |  |  |  | PEAK | PEAK |  |
| Late 22:00 to 02:00 |  |  |  |  | PEAK | PEAK |  |
| Planned |  |  |  |  |  |  |  |

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Confirmed pool | Men confirmed for cluster/day/window | count distinct confirmed | checkin_completed | 15 plus Fri Eve proposed | Shortlist cannot fill honestly |
| Check-in rate | Pinged men checking in | checkins / pings delivered | checkin_completed | Proposed 40% | Ritual or timing wrong |
| Ping ignore rate | No reply to check-in ping | ignored / pings | checkin_ping_sent | Down trend | Spam feeling, adapt frequency down |
| Brief fill rate | Briefs getting qualified shortlist | qualified / briefs | shortlist_shown | Proposed gate 60% | Pool too thin or briefs too narrow |
| Shortlist size | Men shown per brief | mean shown | shortlist_shown | 5, fewer honestly | Padding with offline men |
| Confirmation response | Real-fit ping yes rate and time | yes / pings, median minutes | optin_yes | Fast, track | Stale availability |
| Balance index | Role and hosting mix in confirmed pool | min segment share | checkin_completed | No critical segment empty | Recruit against gaps |
| Widening rate | Briefs needing area/window widening | widened / briefs | shortlist_shown | Down trend | Cluster boundary or density issue |
| Exhaustion rate | Briefs with seen-pool exhausted | exhausted / briefs | shortlist_shown | Track | Same men recycled, expand later |

Engagement detail: [engagement.md](engagement.md).
