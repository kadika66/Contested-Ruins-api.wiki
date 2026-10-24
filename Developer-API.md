# Developer API

Contested Ruins has a public API (`contestedruins-api`, MIT licensed) for checking dormant towns and guardians, and for
reacting when towns fall and are reclaimed. Additions raise the minor version number; anything a plugin relies on is
only removed or changed in a new major version.

Source: [github.com/kadika66/Contested-Ruins-api](https://github.com/kadika66/Contested-Ruins-api). Add it through
[JitPack](https://jitpack.io/#kadika66/Contested-Ruins-api), always as `provided`
(the Contested Ruins plugin carries these classes at runtime):

```xml
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>

<dependency>
  <groupId>com.github.kadika66</groupId>
  <artifactId>Contested-Ruins-api</artifactId>
  <version>1.0.0</version>
  <scope>provided</scope>
</dependency>
```

Gradle (Kotlin):

```kotlin
repositories { maven("https://jitpack.io") }
dependencies { compileOnly("com.github.kadika66:Contested-Ruins-api:1.0.0") }
```

And in your `plugin.yml`:

```yaml
softdepend: [ContestedRuins]
```

## Checks

On `xyz.unbent.contestedruins.ContestedRuinsAPI`. Every method is safe to call when Contested Ruins isn't installed or
running: it answers `false` (or `0`). Call them from the server thread.

| Method | Answers |
|---|---|
| `isAvailable()` | Contested Ruins is enabled |
| `isDormant(Town)` | The town has fallen and is held by the corruption |
| `isCorruptionMob(Entity)` | The entity is a champion, minion or wave mob |
| `isLegacyNation(Nation)` | The nation is in the legacy nations registry |
| `getCorruptionStrength(Town)` | A dormant town's strength (0 if not dormant) |
| `isReclaimInProgress(Town)` | A reclaim attempt is running on the town |

```java
if (ContestedRuinsAPI.isDormant(town)) {
    // no residents, held by the corruption: don't charge it, don't let anyone build there
}
if (ContestedRuinsAPI.isCorruptionMob(entity)) {
    // one of the town's guardians
}
```

If your plugin works without Contested Ruins, only touch these classes after checking
`Bukkit.getPluginManager().isPluginEnabled("ContestedRuins")`, so they're never loaded on servers without it.

## Events

In `xyz.unbent.contestedruins.event`. All fire on the server thread and can't be cancelled.

| Event | When | Gives you |
|---|---|---|
| `TownFellDormantEvent` | A town has gone dormant | the town, its corruption strength, its former nation, and the legacy nation it led, if any |
| `ReclaimStartedEvent` | An attempt started: fee paid, guardians up | the town, the challenger, the type, the fee paid, and the nation (ordinary) or the challenger's town and legacy name (legacy) |
| `TownReclaimedEvent` | A town was won back | the town, the challenger, the type, the nation it now belongs to, the victory reward paid |
| `ReclaimFailedEvent` | An attempt ended without a reclaim | the town, the challenger, the type, and the reason |

Every attempt fires one `ReclaimStartedEvent` and then exactly one of `TownReclaimedEvent` or `ReclaimFailedEvent`,
unless the town itself is deleted mid-attempt. `ReclaimType` is `ORDINARY` (a nation takes the town) or `LEGACY` (a
fallen legacy nation is refounded).

`ReclaimFailedEvent.Reason`:

| Reason | |
|---|---|
| `DIED` | The challenger died |
| `LEFT_TOWN` | The challenger was out of the town (or offline) longer than the away grace |
| `TIMED_OUT` | The attempt ran out of time |
| `ABANDONED` | The challenger used `/reclaim abandon` |
| `CANCELLED` | An admin ended it, the town was woken or stopped being dormant, or the server stopped. No cooldown |
| `COULD_NOT_COMPLETE` | The guardians were beaten, but the town couldn't be handed over (for example the nation no longer exists). The fee is refunded |

```java
@EventHandler
public void onFell(TownFellDormantEvent event) {
    // the town has no residents left: clear anything your plugin keeps for it
    myTownData.remove(event.getTown().getUUID());
}

@EventHandler
public void onReclaimed(TownReclaimedEvent event) {
    Town town = event.getTown();
    Nation nation = event.getNation();
    // for example, give the new owners a welcome gift
}
```

## Example: Garrison

The Garrison town guards plugin uses this API: a town that falls loses its garrison (`TownFellDormantEvent`), guards
treat corruption mobs as hostile and earn training XP for them (`isCorruptionMob`), and a dormant town can't hire
guards (`isDormant`).
