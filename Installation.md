# Installation

## Requirements

| | |
|---|---|
| Server | Paper or a fork such as Purpur. Tested on 26.2 and 26.3 *[confirm server software and build numbers; a 1.21.11 test is planned]*. Java 21 or newer. |
| Required | Towny 0.102.0.10 or newer (also checked against 0.103.2.13) |
| Economy | Needed for towns to fall on their own: they fall when Towny charges upkeep they can't pay, which needs Towny's economy (Vault and an economy plugin). Without one, reclaims are free and towns only fall when an admin uses `/cr town <town> makedormant`. |
| Optional | SiegeWar, EliteMobs, MythicMobs. See [Works With](Works-With). |
| Not supported | Folia |

## Installing

1. Stop the server and put `ContestedRuins.jar` in `plugins/`.
2. Start the server. Contested Ruins creates `plugins/ContestedRuins/` with `config.yml` and the `lang/` folder.
3. Check the console for the `Legacy nations enabled:` line. It lists the legacy nations, pedestal slots and dormant
   towns found.
4. Go through **Before opening to players** below, then run `/cr reload`.

## Before opening to players

The defaults are playable, but these depend on your server's economy and style. Decide them before players start
reclaiming towns.

| Setting | Default | What to decide |
|---|---|---|
| `reclaim.ordinary.fee` | 2500 | What a nation pays to challenge a fallen town. Scale it to what a town costs on your server |
| `reclaim.legacy.fee` | 20000 | What a town pays to refound a fallen legacy nation. Meant to be a big goal |
| `reclaim.*.victory-bank-percent` | 5 | Share of the fee paid into the bank of the town or nation won back. Players are told before they pay |
| `guardians.mode` | `CHAMPION` | One boss at the town spawn, or `WAVES` of mobs across the town |
| `champion.type`, `minions.mob-types` | wither skeleton; zombies, skeletons and others | Your own vanilla, EliteMobs or MythicMobs mobs |
| `reclaim.session-timeout-minutes` | 60 | How long an attempt can run |
| `reclaim.retry-cooldown-minutes` | 30 | Lockout on a town after a failed attempt |
| `reclaim.refund-on-failure` | false | Off on purpose: a failed attempt costs the fee |
| `reclaim.guardian-damage` | `CHALLENGER_SIDE` | Whether outsiders may join someone else's fight (`ANYONE`) |
| `reclaim.self-reclaim.cooldown-hours` | 72 | How long a town's own former residents and nation must wait to reclaim it |
| `loot.minions` | false | Off on purpose: turning it on makes every dormant town a free mob farm |
| `alignments.list` | order, chaos, nature, arcane | Replace with your own factions, religions or houses, or leave empty to turn alignments off |
| `reclaim.legacy.min-town-residents` | 6 | How big a town must be to refound a legacy nation |

Also check:

- **Towny upkeep is on.** Towns only fall when they can't pay upkeep.
- **Who can start a reclaim.** Nation leaders always can. To let other ranks start one, give
  `contestedruins.nation.reclaim.start` to a nation rank. See [Commands and Permissions](Commands-and-Permissions).
- **The wording.** Messages talk about "the corruption" and "champions". To match your server's theme, change them in
  `lang/override/global.yml`. See [Configuration](Configuration#messages).

## Updating

Replace the jar and restart. Your `config.yml` is never overwritten: settings that are new in an update run on their
defaults until you add them. The console lists any setting in your file it doesn't recognise, and any value of the
wrong kind.
