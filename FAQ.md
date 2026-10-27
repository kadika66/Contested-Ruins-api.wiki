# FAQ

Stuck on something not covered here? Ask in the [Discord](https://discord.gg/ACMTFTz7Sq).

**Does it need an economy?**
For towns to fall on their own, yes: towns fall when Towny charges upkeep they can't pay, which needs Towny's economy
(Vault and an economy plugin). Without one, reclaims are free and towns only fall when an admin uses
`/cr town <town> makedormant`.

**Does it need SiegeWar?**
No. Only Towny is required. With SiegeWar, dormant towns can't be besieged. See [Works With](Works-With).

**Towns are still being deleted, or never fall.**
Check that `enabled` and `dormancy.intercept-bankruptcy` are `true`, and that Towny upkeep is on with an economy
installed. Towns only fall at Towny's new day, and with Towny's bankruptcy on they go into debt first and only fall at
their debt cap. Only unpaid upkeep is caught: `/town delete` and inactivity purges delete towns as normal. If Towny's
own ruins are on, bankrupt towns go dormant instead of becoming Towny ruins. See
[Installation](Installation#when-towns-fall).

**A reclaimed town still has money in its bank. Why?**
When a town goes dormant, only its debt is cleared; any money in its bank stays and belongs to the town once it's
reclaimed. Towns that fall to upkeep are usually close to empty, but one you make dormant with
`/cr town <town> makedormant` keeps everything. If you don't want the winner to get it, take it out first with Towny's
`/ta town <town> withdraw <amount>` (check the balance with `/town <town>`).

**I changed a setting and nothing happened.**
Run `/cr reload` and read the console. It names any setting with a wrong value (for example `enabled: ture`), any
setting name it doesn't recognise, and any line it can't read. See [Configuration](Configuration#mistakes-in-the-file).

**The champion doesn't appear.**
It only exists while a player is in the town, and it stands at the town spawn (or the middle of the home block), which
has to be loaded. After it's killed outside an attempt, it re-forms after `champion.respawn-seconds`. In wave mode
there's no champion until an attempt starts, and then only as a final stage if `final-wave-champion` is on.

**I hit someone's champion and it took no damage.**
During an attempt, only the challenger's side can hurt it. Set `reclaim.guardian-damage: ANYONE` to allow anyone. See
[Built to Be Fair](Built-to-Be-Fair).

**I can't reclaim the town I used to live in.**
Former residents and the town's former nation have to wait `reclaim.self-reclaim.cooldown-hours` after it falls, so
nobody can let a town go bankrupt to wipe its debt and buy it straight back.

**Can players farm dormant towns?**
No. Minions drop nothing and give no XP, and the champion only drops its loot when it's slain during an attempt. Wave
mobs only drop loot during an attempt that was paid for: a free one (no economy, or a fee of 0) gives none, so it
can't be started and abandoned for loot. If your champion is a MythicMobs or EliteMobs boss that summons mobs of its own, turn on
`minions.adopt-summons`, or those summons keep their own drops.

**Nations on my server suddenly became legacy nations.**
Either `legacy-registry.auto-add.enabled` is on (off by default from 1.0.0) or every pedestal slot was filled. Remove a
nation with `/cr registry remove <name>`. See [Legacy Nations](Legacy-Nations-and-Alignments).

**A town was woken with `wake` and pays no upkeep.**
It still has its NPC mayor, and upkeep stays off while it does. Give it a mayor with
`/ta town <town> set mayor <player>`: Towny removes the NPC and turns upkeep back on.

**How strong is a champion?**
With the default settings, a 10-plot town has strength 15: its champion has 210 health, armour 10 and a netherite sword,
and calls minions as it's hurt. A legacy capital's has 1.5 times the health. Use that to set your fees.

**A legacy capital has been dormant for ages and nobody can reclaim it.**
Only the mayor of an independent town with enough residents and the right alignment can win back a legacy capital. To
let nations reclaim it instead, run `/cr town <town> setlegacyseat none`.

**How do I get rid of a dormant town?**
Delete it with Towny's `/ta town <town> delete`. Dormant towns never expire on their own.

**I changed a message and nothing happened.**
Messages are loaded at startup, so restart the server. `/cr reload` only re-reads `config.yml`.

**A legacy nation's towns suddenly have monsters.**
Its treasury ran dry: it couldn't pay its upkeep at the last new day. Deposit into the nation bank, and the protections
come back once it holds `restore-upkeep-days` of upkeep. A freshly refounded legacy nation starts with the victory
reward in its bank for this reason.

**The console says data.yml couldn't be read.**
The legacy registry and pedestal slots are in that file. A copy is kept as `data.yml.broken-<time>`, and the file isn't
saved over until you fix it and run `/cr reload`. See [Configuration](Configuration#data-files).

**Does it support Folia?**
No.

**Which versions are supported?**
See [Installation](Installation#requirements).
