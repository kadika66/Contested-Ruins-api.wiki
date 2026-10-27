# How It Works

```mermaid
flowchart LR
    A["Upkeep unpaid<br/>Towny would delete it"] --> B["Dormant<br/>NPC steward holds it"]
    B --> C["Reclaim attempt<br/>fee paid, fight on"]
    C --> D{"Guardians<br/>beaten?"}
    D -- yes --> E["Reclaimed<br/>joins the nation,<br/>reward + governor"]
    D -- no --> F["Attempt failed<br/>cooldown starts,<br/>guardians heal"]
    F -- back to dormant --> B
```

A failed attempt sends the town back to dormant behind a cooldown. Only beating its guardians gives it a new owner.

## A town falls

When Towny would delete a town for not paying upkeep, Contested Ruins stops the delete and the town goes **dormant**
instead. This also works with Towny's own ruins turned on: the town goes dormant rather than becoming a Towny ruin.

- It keeps all its land and buildings.
- Every resident is evicted, it leaves its nation, and an NPC steward holds it.
- Its debt is cleared. Its bank is otherwise left as it is (see the [FAQ](FAQ)).
- Its **corruption strength** is set from its size: claimed plots × `infestation.strength-per-plot`, clamped between
  `min-strength` and `max-strength`. Bigger towns are harder to win back.
- Mobs can't grief its blocks while it's dormant.
- Its Towny settings are left as they were: plot permissions, PvP, fire and explosions. So whether outsiders can build,
  break or open chests in a dormant town, and whether players can fight there, depends on what the town had set when
  it fell.
- Former residents' belongings stay where they were. Their personal plots (except embassy plots) go back to the town, as
  Towny does whenever someone leaves a town.

Only an unpaid upkeep makes a town dormant: a `/town delete` or a town emptied by Towny's inactivity purge is deleted
as normal, except a legacy nation's capital. A dormant town stays until it's reclaimed; admins can remove one with
Towny's `/ta town <town> delete`. Admins can also make a town dormant with `/cr town <town> makedormant`.

## The guardians

`guardians.mode` picks what a challenger has to beat.

- **Champion** (default): one corrupted champion stands at the town spawn (or the middle of the home block) and
  appears when players walk in. Its health grows with the corruption strength (with the defaults, a 10-plot town has
  strength 15 and a champion with 210 health, armour 10 and a netherite sword; a legacy capital's has 1.5 times the
  health), and a boss bar shows it to everyone in
  the town. When hit, it calls minions, with bigger waves as its health drops. It's pulled back if it's lured away or
  trapped. Killed with no attempt running, it re-forms after `champion.respawn-seconds` and drops nothing.
- **Waves:** nothing guards the town until an attempt starts. Then the corruption rises in waves across the town's
  claims, near the challenger's side, with a boss bar counting what's left. Clear every wave to win. The total grows
  with the corruption strength. With `waves.final-wave-champion`, the champion rises as a last stage.

Guardians only exist while players are in the town and are never saved, so they're safe across restarts and don't
build up in unloaded chunks.

## Reclaiming

Stand in the dormant town and run `/reclaim start`. The confirm prompt shows the fee and the victory reward; accept
with `/confirm`. Only one attempt can run on a town at a time. `/reclaim info` shows a town's strength, fee, reward and
any cooldown before you start, and `/reclaim status` shows how the fight is going.

- **Ordinary reclaim:** a nation's leader (or a rank you allow) can try. The fee comes from the nation bank. Win, and
  the town joins that nation.
- **Legacy reclaim:** at the fallen capital of a legacy nation. See
  [Legacy Nations and Alignments](Legacy-Nations-and-Alignments).

**The challenger** is the one player who ran `/reclaim start`. Others on their side can fight too, but only the
challenger has to stay alive and inside the town; logging out counts as leaving. An attempt **fails** if the challenger
dies, stays out of the town longer than `reclaim.away-grace-seconds` (90 seconds by default), runs out of time, or uses
`/reclaim abandon`. If PvP is on in the dormant town, a rival can make the attempt fail by killing the challenger. A failed attempt puts the town on cooldown, and the guardians heal. The fee isn't
refunded unless `reclaim.refund-on-failure` is on. It's always refunded if the server stops mid-attempt.

## Winning

- The town joins the challenger's nation (ordinary), or the legacy nation is refounded (legacy).
- **Victory reward:** `victory-bank-percent` of the fee goes into the bank of the town (ordinary) or the refounded
  nation (legacy). For a legacy nation this also covers its first upkeep, since a refounded nation starts with an empty
  bank.
- The reclaimed town is its own town in the nation. It isn't merged into one of the nation's existing towns.
- The town is still run by its NPC steward. The nation leader picks a **governor** with
  `/reclaim governor <town> <player>`, and the player accepts with `/confirm`. The governor must be online and belong
  to no town. Upkeep starts again from then.
- **Until a governor is appointed, the town pays no upkeep**, with no time limit. A nation could hold reclaimed towns
  this way indefinitely. If that doesn't suit your server, make it a house rule, or have staff set a mayor with
  `/ta town <town> set mayor <player>`.
