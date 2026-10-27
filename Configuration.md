# Configuration

Everything is in `plugins/ContestedRuins/config.yml`, explained by a comment on each setting. Change it, then run
`/cr reload`.

## config.yml at a glance

| Section | What it controls |
|---|---|
| `enabled` | The master switch. `false` leaves bankruptcy to Towny |
| `dormancy` | Catching bankrupt towns, and clearing their debt |
| `infestation` | Corruption strength from town size, mob griefing and sunburn in dormant towns, and the server-wide mob limit |
| `guardians` | Champion or waves |
| `champion` | The champion's mob, health, damage, armour, size, gear, leash, respawn time and boss bar |
| `minions` | When and how many minions the champion calls, their limit and their mob table, and `adopt-summons` (turn on for a champion that summons its own mobs) |
| `waves` | How many wave mobs, in how many waves, how far from players, and the wave boss bar |
| `loot` | Which guardians drop loot and XP |
| `reclaim` | Time limit, away grace, cooldowns, refunds, who can hurt guardians, the self-reclaim cooldown, and the fees and rewards for ordinary and legacy reclaims |
| `alignments` | Your alignment list, how each one is shown, extra command names and the change cooldown |
| `legacy-treasury`, `legacy-protection`, `legacy-registry` | How legacy nations survive, what's protected, and how nations join the registry |
| `name-history`, `pedestals` | Date format for former names, and the pedestal book layout |

The settings to decide before players start are listed on [Installation](Installation#before-opening-to-players).

## Mistakes in the file

Contested Ruins checks `config.yml` every time it loads it, and never writes over it:

- **A line it can't read** (a tab, a missing quote): at startup it runs on its default settings, so bankrupt towns are
  still caught, and says so in the console and to admins when they join. `/cr reload` on a broken file keeps the
  settings already in use. The console names the problem and the line.
- **A value of the wrong kind** (`enabled: ture`, `fee: 25oo`): the console names the setting and the default used
  instead.
- **A setting it doesn't know** (a misspelt name, wrong indentation): listed in the console and ignored.
- **A choice that doesn't exist** (`guardians.mode: WAVE`): the console lists the valid choices.

## Messages

Messages live in `lang/`, and use Towny's translation system. The original lines are in
`lang/reference/en-US.yml`. To change one, copy its line into `lang/override/global.yml` and edit it there, so updates
don't overwrite your wording. A message in `global.yml` replaces that message in every language.

**Message changes need a restart.** `/cr reload` only re-reads `config.yml`; the language files are loaded when the
server starts.

## Data files

| Where | What |
|---|---|
| `plugins/ContestedRuins/data.yml` | The legacy nations registry and pedestal slots. Edit them with `/cr`, not by hand while the server runs |
| Towny's own database | Per-town and per-nation state (dormancy, alignment, cooldowns, treasury), stored as Towny metadata, so it lives and dies with the town or nation |

If `data.yml` can't be read, a copy is kept as `data.yml.broken-<time>`, the registry and pedestals are empty until
it's fixed, and the file isn't saved over. Fix it (or restore the copy) and run `/cr reload`.
