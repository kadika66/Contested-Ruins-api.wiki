# Staff Guide

What your moderators and admins need to know to answer questions and fix problems. For what players see, link them
to [For Players](For-Players).

## The short version

- A town falls (goes **dormant**) only when it can't pay Towny upkeep, at Towny's new day. A `/town delete` or an
  inactivity purge deletes a town as normal.
- A dormant town keeps its land and builds, has no residents and no nation, and is held by an NPC steward.
- A nation wins it back with `/reclaim start` and a fight. The player who runs it is **the challenger**: if they die,
  log out, or leave the town for more than 90 seconds, the attempt fails.
- During an attempt only the challenger's side (their nation, or their town in a legacy reclaim) can hurt the champion
  and wave mobs. Minions can be killed by anyone.
- Dormant towns never expire.

## Common questions and their answers

| Player says | What's happening |
|---|---|
| "The champion is bugged, my hits do nothing" | They aren't on the challenger's side. Only the challenger's nation (or town, for a legacy reclaim) can hurt it during an attempt |
| "Our attempt failed for no reason" | The challenger left the town, logged out or died. Leaving for more than `reclaim.away-grace-seconds` (90 by default) counts |
| "I can't reclaim my old town" | Former residents and the former nation must wait `reclaim.self-reclaim.cooldown-hours` (72) after it falls |
| "We can't reclaim this capital" | It's a fallen legacy nation's capital. Only the mayor of an independent town with enough residents and the right alignment can |
| "We won but nothing changed" | The town is run by its NPC steward until the nation leader appoints a governor with `/reclaim governor <town> <player>`. The governor must be online and in no town |
| "Someone broke into the dormant town" | Dormant towns keep their old Towny plot permissions and PvP. What outsiders can do there depends on what the town had set |
| "Where did my stuff go?" | It's where they left it. Their plots went back to the town (embassy plots excepted) |
| "`/town reclaim` doesn't work" | That's Towny's own command for Towny ruins. Dormant towns use `/reclaim` |

## Commands to handle with care

| Command | Watch out |
|---|---|
| `/cr town <town> makedormant` | Not a test command. Every resident is evicted and the town leaves its nation. On a legacy nation's capital, the **whole nation is disbanded** and its towns freed. Money in the town bank stays for whoever reclaims it: take it out first with `/ta town <town> withdraw <amount>` if you don't want that |
| `/cr town <town> wake` | Ends dormancy without a fight, but leaves the NPC mayor, no nation and the town closed. Finish with `/ta town <town> set mayor <player>`, which removes the NPC and turns upkeep back on |
| `/cr pedestal link` | With the default `register-legacy-when-full: true`, linking the last empty slot turns every linked nation into a legacy nation. A single test slot is the last slot |
| `/cr registry add` | A legacy nation can't go bankrupt, its leader can't delete it, and it falls with its capital |
| `/cr town <town> cancelreclaim` | Ends an attempt with no cooldown and refunds the fee. Use it for real problems (a crash, a bug), not to give a nation a free retry |

## Fixing things

| Problem | Fix |
|---|---|
| A legacy capital nobody can reclaim | `/cr town <town> setlegacyseat none` opens it to ordinary reclaims |
| A dormant town that should go for good | `/ta town <town> delete` |
| A town that fell by mistake | `/cr town <town> wake`, then `/ta town <town> set mayor <player>`, then add its residents and nation back with Towny |
| A nation became a legacy nation by mistake | `/cr registry remove <name>` |
| A reclaimed town with no governor and no upkeep | Ask the nation leader to appoint one, or set a mayor with `/ta town <town> set mayor <player>` |
| A town wants to change its alignment early | `/cr town <town> setalignment <alignment>` ignores the cooldown |

## How strong is it?

With the default settings a 10-plot town has strength 15. Its champion has 210 health, armour 10 and a netherite sword,
and calls more minions as its health drops. A legacy capital's champion has 1.5 times the health. `/reclaim info
<town>` shows any town's strength.
