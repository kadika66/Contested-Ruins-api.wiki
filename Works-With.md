# Works With

None of these are needed. Each one is used when it's installed and skipped quietly when it isn't.

## EliteMobs

Use `elitemobs:<boss file>` as the champion (for example `champion.type: 'elitemobs:corrupted_warlord.yml'`), or as a
`minions.mob-types` entry with a weight (`'elitemobs:corrupted_husk.yml:2'`). EliteMobs then controls that mob's
health, damage, powers and loot, so set its drops in EliteMobs.

## MythicMobs

Use `mythicmobs:<internal name>` the same way (`champion.type: 'mythicmobs:SkeletalKnight'`,
`'mythicmobs:SkeletalMinion:3'` in `minions.mob-types`). MythicMobs then controls that mob's health, damage, skills
and loot. A name MythicMobs doesn't know is logged, and a wither skeleton champion is used instead.

The mob's level grows with the town's corruption strength: `mythicmobs-base-level + strength ×
mythicmobs-level-per-strength`, rounded, set separately under `champion` and `minions`. With the defaults, a
one-chunk town (the minimum strength, 5) has a level 2 champion.

- A level only changes a MythicMobs mob's stats if its mob file has `LevelModifiers` (health, damage and so on per
  level). Without them every level fights the same.
- To see the level in game, add `<caster.level>` to the mob's `Display`, for example
  `Display: '&6Skeleton King &7Lv.<caster.level>'`.

Tested on Paper 1.21.11: MythicMobs champions and minions, level scaling, reclaims, the fair-fight rules and loot.

## Bosses that summon their own minions

Some MythicMobs and EliteMobs bosses summon mobs of their own (a skill or a power), such as a Skeleton King calling
skeletal minions. When one of these is your champion, **its own summons fight alongside the corruption's minions, so
the reclaim is harder.** Pick a boss without summons if you want the fight to stay as Contested Ruins tunes it.

**If your champion summons its own mobs, turn on `minions.adopt-summons`.** It's off by default, because the minions
Contested Ruins calls itself (`minions.mob-types`) never need it. When it's on, any mob another plugin spawns within
`minions.adopt-radius` blocks (16) of a corrupted mob becomes one of the town's minions. It:

- counts toward `minions.max-alive` and `infestation.max-mobs-server-wide`, and doesn't spawn once either is full;
- follows `loot.minions`, so by default it drops nothing (no loot farm from hitting the boss for free);
- is pulled back into the town if it strays, and despawns with the town;
- spawns even in a town with mobs off, like any minion, so the boss summons the same near a border as in the middle of
  town.

Mobs spawned inside another town's claims are never adopted. With the setting off, a boss's summons are left entirely to
its plugin: they keep their own drops (so players could farm them by hitting the champion outside an attempt), ignore
the caps, aren't cleaned up, and Towny's mob rules apply to them. In a town with mobs off, they then only appear where
they land outside the town's claims.

Check that your MythicMobs version supports your server version: the free MythicMobs 5.13.0 lists Paper 1.21.4 to
26.2, and newer server versions may need its premium builds.

Every guardian, vanilla, EliteMobs or MythicMobs, spawns even in towns where Towny has mob spawning off.

## SiegeWar

A dormant town can't be besieged, and any siege or occupation on a town ends when it falls.
