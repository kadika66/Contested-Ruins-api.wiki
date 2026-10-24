# Commands and Permissions

## Player commands

| Command | Who | What it does |
|---|---|---|
| `/reclaim list` | anyone | Lists the dormant towns |
| `/reclaim info [town]` | anyone | A dormant town's strength, how it can be reclaimed, the fee, the reward and any cooldown |
| `/reclaim start` | nation leaders, or a rank with `contestedruins.nation.reclaim.start`; for a legacy reclaim, the mayor of an independent town | Starts an attempt on the dormant town you're standing in, after you confirm the fee |
| `/reclaim status` | the challenger | Champion health or wave progress, and time left |
| `/reclaim abandon` | the challenger | Gives up the attempt. It counts as a failure |
| `/reclaim governor <town> <player>` | the nation leader | Offers a reclaimed town to a player with no town (or one already living there) as its governor. They accept with `/confirm` |
| `/town set alignment <alignment\|multi\|none>` | mayors, or a rank with `contestedruins.town.setalignment` | Sets your town's alignment |
| `/nation namehistory [nation]` | anyone | A legacy nation's former names |

## Admin commands

`/contestedruins`, shortened to `/cr` or `/ruins`. All need `contestedruins.command.admin`.

| Command | What it does |
|---|---|
| `/cr reload` | Reloads `config.yml`. A file with a mistake isn't loaded and your current settings stay |
| `/cr town <town> makedormant` | Makes a town dormant now, after a confirm. Anything in its bank stays for whoever reclaims it |
| `/cr town <town> wake` | Ends dormancy without a fight |
| `/cr town <town> setinfestation <strength>` | Sets a dormant town's corruption strength |
| `/cr town <town> cancelreclaim` | Ends the running attempt with no cooldown and refunds the fee |
| `/cr town <town> clearcooldown` | Lets the town be challenged again right away |
| `/cr town <town> setalignment <alignment\|none>` | Sets a town's alignment, with no cooldown |
| `/cr town <town> setlegacyseat <nation\|none>` | Marks a dormant town as a fallen legacy nation's capital |
| `/cr registry list\|add <nation>\|remove <name>` | The legacy nations registry |
| `/cr registry setalignment <name> <alignment\|none>` | A legacy nation's alignment |
| `/cr registry autoadd` | Runs the automatic registry check now |
| `/cr nation <nation> setalignment <alignment\|none>` | Sets a nation's alignment, overriding its capital's |
| `/cr nation <nation> corrupt\|restore` | Runs a legacy nation's treasury dry, or restores it |
| `/cr pedestal list\|create <id> [world x y z]\|remove <id>` | Pedestal slots. `create` with no location uses the lectern you're looking at |
| `/cr pedestal link <id> <nation>\|unlink <id>\|refresh [id]` | Links a pedestal to a nation, or rewrites its book |

## Permissions

| Node | Default | What it allows |
|---|---|---|
| `contestedruins.admin` | op | Everything below |
| `contestedruins.command.admin` | op | All `/cr` commands |
| `contestedruins.nation.reclaim.start` | nobody | Start a reclaim for your nation. Nation leaders can always do this |
| `contestedruins.town.setalignment` | nobody | Set your town's alignment. Mayors can always do this |

The two player nodes work best given to a Towny rank, so they follow the player's role in their town or nation. In
Towny's `townyperms.yml`, for example, this lets a nation's assistants start reclaims and a town's assistants set its
alignment:

```yaml
towns:
    ranks:
        assistant:
            - contestedruins.town.setalignment
nations:
    ranks:
        assistant:
            - contestedruins.nation.reclaim.start
```

Add the lines to the ranks you already have; don't replace the whole file. Then reload Towny's permissions with
`/ta reload perms`.
