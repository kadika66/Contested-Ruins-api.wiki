# Legacy Nations and Alignments

Both are extras on top of reclaiming.

- **Legacy nations are opt-in.** No nation becomes one until you add it with `/cr registry add`, turn on
  `legacy-registry.auto-add.enabled`, or fill every pedestal slot (see the warning under Pedestals).
- **Alignments are on by default** with placeholder names (order, chaos, nature, arcane), so `/town` shows
  "Alignment: None" until a town picks one. Replace the names with your own, or empty `alignments.list` to turn them
  off.

## Legacy nations

Legacy nations are your server's great nations, kept in a registry. They don't end the way ordinary nations do: they
can only fall with their capital, and they can come back.

- **Getting into the registry:** an admin adds a nation with `/cr registry add <nation>`. With
  `legacy-registry.auto-add.enabled: true`, a nation also qualifies by itself at a Towny new day (by default 60+ days
  old, 3+ towns, 20+ residents), up to `legacy-registry.max-size`. Filling every pedestal slot also registers the
  nations linked to them.
- **No bankruptcy:** when a legacy nation can't pay its upkeep, it isn't deleted. Its treasury "runs dry" instead, and
  monsters are forced on in all its towns until the bank can cover `legacy-treasury.restore-upkeep-days` of upkeep
  again. With `consume-offering`, that amount is taken from the bank as the protections return.
- **Protected:** the leader can't disband it, the capital can't leave or delete itself, and a capital that drops below
  Towny's resident minimum doesn't get the nation deleted (Towny can still move the capital to a bigger member town).
  Each rule is in `legacy-protection`.
- **Falling:** when the capital goes dormant, the nation falls with it. Its other towns become independent and keep
  their land, and its name is reserved so nobody else can take it.
- **Coming back:** at the fallen capital, the mayor of an independent town (no nation) with at least
  `reclaim.legacy.min-town-residents` residents and a matching alignment can try a **legacy reclaim**. The fee comes
  from their town bank. Win, and the nation is refounded under its old name, with their town as the capital and the
  old capital as a member.
- **Only a town can win back a legacy capital, never a nation.** If no independent town qualifies, the capital stays
  dormant. To open it to ordinary reclaims instead, run `/cr town <town> setlegacyseat none`.
- **Name history:** renames are recorded, shown on `/nation` and in `/nation namehistory`, and kept through a fall and
  refound.
- **Pedestals:** lecterns that hold a book about a legacy nation, rewritten automatically as it changes. Look at a
  lectern and run `/cr pedestal create <id>`, then `/cr pedestal link <id> <nation>`. The book's layout is in
  `pedestals.book`.

> **Careful when trying pedestals out.** With `pedestals.register-legacy-when-full: true` (the default), linking the
> last empty slot registers every linked nation as a legacy nation. If you create a single slot to see how the book
> looks, that slot is the last one, so the nation you link becomes a legacy nation at once. Set
> `register-legacy-when-full: false` first, or test with a throwaway nation and remove it with
> `/cr registry remove <name>`.

## Alignments

Alignments are tags for towns, such as factions, religions, houses or elements; you choose the list in
`alignments.list`. A mayor sets one with `/town set alignment <alignment|multi|none>`, with a cooldown between changes
(`alignments.change-cooldown-hours`). It shows on `/town` and `/nation`. A nation's alignment is the one an admin set
for it, otherwise its capital's. Picking carefully matters: after a change, a town has to wait
`change-cooldown-hours` (72 by default) before it can change again. An admin can set it any time with
`/cr town <town> setalignment`.

Alignments matter for one thing: a legacy reclaim needs a town with the fallen nation's alignment, so a town with no
alignment can't refound an aligned legacy nation. For a multi-aligned
nation, `reclaim.legacy.multi-alignment-rule` decides who may try. Leave `alignments.list` empty and alignments are
off, so any town can try a legacy reclaim.
