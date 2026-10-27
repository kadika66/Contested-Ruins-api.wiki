# Built to Be Fair

Each guard is on by default and can be changed in `config.yml`.

| Problem | What stops it | Setting |
|---|---|---|
| Kill stealing, or griefing someone else's attempt | During an attempt, only the challenger's side can hurt the champion and wave mobs: the challenger, members of the reclaiming nation (ordinary) or residents of the challenger's town (legacy). Arrows, potions, pets and TNT count as the player behind them, and damage nobody is behind (iron golems, dispensers) is blocked. The guardians ignore outsiders, and waves only rise near the challenger's side. Minions are fair game for anyone, so nobody is left defenceless | `reclaim.guardian-damage`, `reclaim.guardian-damage-allies` |
| Letting your own town go bankrupt to wipe its debt, then taking it back cheaply | Nobody who lived in the town when it fell, and not its former nation, can start a reclaim of it for a while | `reclaim.self-reclaim.cooldown-hours`, `include-legacy` |
| Farming dormant towns for loot and XP | Minions drop nothing. If your champion is a MythicMobs or EliteMobs boss that summons its own mobs, turn on `minions.adopt-summons` so those count as minions too. The champion only drops its loot when it's slain during an attempt, and wave mobs only during a paid one | `loot.minions`, `loot.champion`, `loot.wave-mobs`, `minions.adopt-summons` |
| Luring or trapping guardians | The champion and its minions are pulled back if they leave the town or stray too far, and wave mobs are pulled back onto the town's claims | `champion.leash-radius` |
| Lag from many fights at once | Per-town limits on minions and wave mobs, plus a server-wide limit. With `minions.adopt-summons` on, a boss's own summons count toward them. Champions always rise | `minions.max-alive`, `waves.max-alive`, `infestation.max-mobs-server-wide` |
| Paying and quitting to reset a fight | A failed attempt starts a cooldown on the town, and the guardians heal | `reclaim.retry-cooldown-minutes` |

EliteMobs and MythicMobs mobs run their own loot and AI. If you use them as guardians, set their drops in that plugin
as well. A boss that summons its own minions makes the reclaim harder; turn on `minions.adopt-summons` so its summons follow the
minion rules. See
[Works With](Works-With#bosses-that-summon-their-own-minions).
