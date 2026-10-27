# Installation

## Requirements

| | |
|---|---|
| Server | Paper or a fork such as Purpur. Tested on Purpur 26.3 (build 2647), Purpur 26.2 (build 2618) and Paper 1.21.11 (build 132). Java 21 or newer. |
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
| `alignments.list` | order, chaos, nature, arcane | **On by default with placeholder names**, so every `/town` screen shows "Alignment: None". Replace them with your own factions, religions or houses, or leave the list empty to turn alignments off |
| `legacy-registry.auto-add.enabled` | false | Turn on to let your oldest, biggest nations become legacy nations on their own. A legacy nation can't go bankrupt or be deleted, and falls with its capital. See [Legacy Nations](Legacy-Nations-and-Alignments) |
| `minions.adopt-summons` | false | Turn on if your champion is a MythicMobs or EliteMobs boss that summons mobs of its own. See [Works With](Works-With#bosses-that-summon-their-own-minions) |
| `reclaim.legacy.min-town-residents` | 6 | How big a town must be to refound a legacy nation |

Also check:

- **Who can start a reclaim.** Nation leaders always can. To let other ranks start one, give
  `contestedruins.nation.reclaim.start` to a nation rank in Towny's `townyperms.yml`. **Don't give it to a default
  group in LuckPerms or another permissions plugin:** then any member of any nation, including a brand-new recruit,
  could spend their nation's bank on a reclaim fee. See [Commands and Permissions](Commands-and-Permissions).
- **The wording.** Messages talk about "the corruption" and "champions". To match your server's theme, change them in
  `lang/override/global.yml`. See [Configuration](Configuration#messages).

## When towns fall

Contested Ruins doesn't make towns fall: Towny does, when a town can't pay its upkeep. So check Towny's `config.yml`:

- **Upkeep is on:** `economy.daily_taxes.enabled: true`, with a town upkeep price above 0
  (`economy.daily_taxes.price_town_upkeep`, or the plot-based upkeep settings). It needs an economy plugin with Vault.
- **It happens at Towny's new day**, not straight away (`plugin.day_timer.new_day_time`). To test without waiting, run
  Towny's `/ta newday`, or make a town dormant with `/cr town <town> makedormant`.
- **If Towny's bankruptcy is on** (`economy.bankruptcy.enabled: true`), a town that can't pay goes into debt first and
  only falls when it reaches its debt cap (`economy.bankruptcy.debt_cap`). That can take days, so the plugin can look
  like it isn't working. Turn bankruptcy off, or lower the cap, if you want towns to fall sooner.

**Only an unpaid upkeep makes a town dormant.** A mayor's `/town delete`, or Towny deleting a town whose last resident
was purged for inactivity, deletes it as normal. The exception is a legacy nation's capital, which can't delete itself
and goes dormant when it loses its last resident.

**A dormant town stays until it's reclaimed.** It never expires. To remove one for good, an admin can delete it with
Towny's `/ta town <town> delete`.

## Updating

Replace the jar and restart. Your `config.yml` is never overwritten: settings that are new in an update run on their
defaults until you add them. Each update's notes list its new settings. To see them with their comments, open the new
jar with any zip tool and read the `config.yml` inside, or rename your own file, start the server once to get a fresh
one, and copy your values back. The console lists any setting in your file it doesn't recognise, and any value of the
wrong kind.
