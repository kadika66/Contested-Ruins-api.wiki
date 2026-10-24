# Legacy Nations and Alignments

Both are optional extras on top of reclaiming. Leave them alone and the plugin works with plain Towny nations.

## Legacy nations

Legacy nations are your server's great nations, kept in a registry. They don't end the way ordinary nations do: they
can only fall with their capital, and they can come back.

- **Getting into the registry:** an admin adds a nation with `/cr registry add <nation>`. Or it qualifies by itself at
  a Towny new day (by default 60+ days old, 3+ towns, 20+ residents), up to `legacy-registry.max-size`. Filling every
  pedestal slot also registers the nations linked to them.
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
- **Name history:** renames are recorded, shown on `/nation` and in `/nation namehistory`, and kept through a fall and
  refound.
- **Pedestals:** lecterns that hold a book about a legacy nation, rewritten automatically as it changes. Look at a
  lectern and run `/cr pedestal create <id>`, then `/cr pedestal link <id> <nation>`. The book's layout is in
  `pedestals.book`.

## Alignments

Alignments are tags for towns, such as factions, religions, houses or elements; you choose the list in
`alignments.list`. A mayor sets one with `/town set alignment <alignment|multi|none>`, with a cooldown between changes
(`alignments.change-cooldown-hours`). It shows on `/town` and `/nation`. A nation's alignment is the one an admin set
for it, otherwise its capital's.

Alignments matter for one thing: a legacy reclaim needs a town with the fallen nation's alignment. For a multi-aligned
nation, `reclaim.legacy.multi-alignment-rule` decides who may try. Leave `alignments.list` empty and alignments are
off, so any town can try a legacy reclaim.
