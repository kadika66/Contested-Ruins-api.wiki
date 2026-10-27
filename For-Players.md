# For Players

What players need to know, written so you can link it from your server's guide. Fees, times and rules below are the
defaults; your server may have changed them, and `/reclaim info <town>` always shows the real numbers.

## When a town falls

A town that can't pay its upkeep doesn't vanish. It falls to the corruption and goes **dormant**:

- Its land and buildings stay. Everyone living there is removed from it, and it leaves its nation.
- What you left inside stays where it was, but the town is no longer yours. Your own plots go back to the town.
- It's held by the corruption until someone wins it back. `/reclaim list` shows every dormant town.

If your town falls, you and the town's old nation can't reclaim it yourselves for a while (72 hours by default). Join
or found another town, or let another nation take it back.

## Winning a town back

1. **Who can try:** your nation's leader, or a rank your server allows. The fee is paid from the nation bank.
2. **Check first:** stand in the town, or use `/reclaim info <town>`, to see its strength, the fee, the reward and any
   cooldown.
3. **Start:** stand in the dormant town and run `/reclaim start`, then `/confirm`. The person who runs it is **the
   challenger**.
4. **Fight:** defeat the corrupted champion at the town spawn, or every wave of the corruption, depending on your
   server. A boss bar shows the progress, and `/reclaim status` shows the time left.
5. **Win:** the town joins your nation, and part of the fee comes back into its bank as a reward. Your nation leader
   then appoints a **governor** with `/reclaim governor <town> <player>`. The governor must be online and must not
   belong to another town.

**The challenger must stay alive and inside the town.** If the challenger dies, logs out, or stays outside the town
for more than 90 seconds, the attempt fails. Everyone on your side can fight; the challenger just has to survive.

**Only your side can hurt the guardians:** your nation's members (for a legacy reclaim, your town's residents).
Friends from other nations can't help, and outsiders can't steal the kill.

**If an attempt fails** (the challenger dies or leaves, time runs out, or you `/reclaim abandon`), the fee is gone,
the guardians heal, and the town can't be challenged again for a while (30 minutes by default).

## Legacy nations

Some servers have **legacy nations**: great nations that can't go bankrupt and fall only when their capital falls.
Their fallen capital can't be won by a nation. Instead, the mayor of a town with no nation, enough residents (6 by
default) and the matching alignment can refound the legacy nation under its old name, with their own town as the new
capital. The fee comes from that town's bank.

A town's **alignment** (if your server uses them) is set by its mayor with `/town set alignment <alignment>`. Choose
carefully: after a change, you have to wait before changing again (72 hours by default).

## Not to be confused with

**`/town reclaim`** is Towny's own command for Towny ruins. Dormant towns are won back with **`/reclaim`**, by
fighting for them.
