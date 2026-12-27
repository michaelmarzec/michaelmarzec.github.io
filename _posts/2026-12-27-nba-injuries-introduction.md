---
layout: post
title: "NBA Injuries: Introduction"
comments: false
---

<h3 style="text-align: center;"><a href="https://nbainjury.app/"><ins>nbainjury.app</ins></a></h3>

I find that preseason NBA discussions underweight a specific nuance: how prior-season injuries impacted outcomes. At the simplest level, a 45-win team that lost a star for two months is a different prior than a 45-win team that stayed healthy. I went looking for a simple public tracker that could re-center how prior-season injuries affected performance, so I could improve my priors, and I could not find one, so I built one.

[nbainjury.app](https://nbainjury.app/) estimates minutes, games, wins, and salary lost for each team. Wins are rated with [DARKO DPM](https://www.darko.app/) versus an average replacement player (DPM = 0.0). That is, if a +4.0 player sits, those minutes are treated as if filled by a league-average player. By default, a game counts when the official NBA injury report lists a player Out with Injury/Illness and that team actually played that night. There is also a toggle for all missed games, which uses games played and includes rest, personal reasons, and coach’s decisions.

Through December 26, the Minnesota Timberwolves have lost about 4.1 wins to injury, with Anthony Edwards accounting for about 3.0 of that. Revised standings add those estimated wins back to each team’s actual record, which is the re-centering I wanted when judging whether a season matched the team’s talent. The standings are readjusted to avoid inflating total wins. This is still a proof of concept: it does not replay the schedule, and it does not model the actual next man up. If you have thoughts on the metric or the site, please feel free to reach out!
