# Works With

None of these are needed. Each one is used when it's installed and skipped quietly when it isn't.

## EliteMobs

Use `elitemobs:<boss file>` as the champion (for example `champion.type: 'elitemobs:corrupted_warlord.yml'`), or as a
`minions.mob-types` entry with a weight (`'elitemobs:corrupted_husk.yml:2'`). EliteMobs then controls that mob's
health, damage, powers and loot, so set its drops in EliteMobs.

## MythicMobs

*[Not yet tested in-game: test before release, or remove this section.]*

Use `mythicmobs:<internal name>` the same way (`champion.type: 'mythicmobs:SkeletalKnight'`,
`'mythicmobs:SkeletalMinion:3'` in `minions.mob-types`). The mob's level grows with the town's corruption strength,
set by `mythicmobs-base-level` and `mythicmobs-level-per-strength` under `champion` and `minions`. A name MythicMobs
doesn't know is logged, and a wither skeleton champion is used instead.

Check that your MythicMobs version supports your server version: the free MythicMobs 5.13.0 lists Paper 1.21.4 to
26.2, and newer server versions may need its premium builds.

EliteMobs and MythicMobs guardians spawn even in towns where Towny has mob spawning off.

## SiegeWar

A dormant town can't be besieged, and any siege or occupation on a town ends when it falls.
