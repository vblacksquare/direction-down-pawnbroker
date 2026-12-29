# The Pawnbroker

Another boss of the first planet. Who comes there is drawn evenly among all that wait: she or the Rotten Tree, 50% each,
and less for either with every boss another mod adds. An old moneylender with an axe that has a
percent sign cut through it, and a bouquet she never puts down.

| What she does | How to live through it |
| --- | --- |
| **Sweep.** Whoever stands by her gets the axe round in a wide arc | Jump, back out, or get behind her |
| **Leap.** Throws herself at whoever keeps off, axe first | Leave the red circle; then she is busy tugging the axe out |
| **Graphs.** Plots `y = sin x` over the ground, through a zero of which her target stands, and right after it `y = cos x` in the same axes. Then both lines slide along the axis | Two steps along the axis take you between the lines; a jump clears either, and so does flying over |
| **Coins**, at whoever keeps off, and at those who fly before anything else. Knocks them out of the ground with her axe: one, then two, then four side by side, each thrown ahead of whoever moves | Three raps, three turns: change your way after each |
| **Calling in.** Every coin on the ground comes home to her along a line | Take the coins before she does; step out of the lines |
| **Audit.** Seizes the whole squad and sets everybody a sum of their own: percentages, multiplication, division, harder the longer the fight and for one who owes | Answer in time. A wrong answer or none is Debt: damage −10%, health regeneration −15% for each, up to five, until the planet is left behind |

**Interest.** Coins lie where she landed and where the coins she threw missed. They grow: worth 1, after 7 seconds 2,
after 15 seconds 4. A hero who walks over one takes it: 4 in value pays one Debt off, and a full purse pays the next wrong
answer before it is written down.

She has no phases: all of this is there from the first second.

Needs a game with mod API 1.34.

The game's launch flag `--test-boss=pawnbroker` has her wait on the first level whatever the draw. Without it she comes as
often as any other boss there.

The hook `pawnbroker.ask` of this mod changes what she asks, one player at a time, for other mods to use:

```gdscript
api.on("pawnbroker.ask", func(ctx: Dictionary) -> void:
	ctx.text = "MYMOD_CAPITAL"      # a translation key; ctx.values fills its {0}, {1}, ...
	ctx.values = []
	ctx.choices = ["MYMOD_PARIS", "MYMOD_ROME", "MYMOD_OSLO"]
	ctx.right = 0                   # which of them is right; the clients are never told
	ctx.time = 12.0)                # seconds; ctx.cancel = true lets this player off
```

Effects to redraw (`api.vfx`): `pawn_notes`, `pawn_petals`, `pawn_break`, `pawn_paid`, `pawn_debt`, `pawn_taken`. Her curse is the effect
`pawn_debt`. The attack shape `pawn_graph` (`graph.gd`) draws either function: `values.fn` is `"sin"` or `"cos"`,
`values.amplitude` its height in metres, `values.then` the attack that follows in the same axes; `pawn_run` is the two lines sliding. Where her
coins lie is the synced state `coins` (`coins.gd`).

A mod of the game Direction Down.

## Play it

In the game's client (**Mods**, **My mods**) or in the game's mods menu, install `vblacksquare/direction-down-pawnbroker`.

## Find it

Tags: `boss`, `sound`.

The list of mods finds it by its name, its author and these words. The repository has the tags as GitHub topics too,
beside `direction-down-mod`, which is what puts a mod on the list.

## Change it

The installed game runs the mod straight from this folder (on macOS the program is inside the `.app`):

```bash
<game> -- --mod-dev="$PWD"
```

`reload` in the console takes a change in. `--check-mod="$PWD"` says what is wrong with the mod, `--pack-mod="$PWD"` makes
`build/pawnbroker.pck`. The mod API is described in `docs/modding.md` and `docs/modding-tutorial.md`, which come with the game.
For a mod of your own change `id`, `name`, `author` and `repo` in `mod.json`, and the folder's texts in `lang/`.

`tools/release.sh` releases the next version: it writes `version` into `mod.json`, commits, tags `v<version>` and says
what to push. On the tag the workflow packs the mod and attaches the pack. What changed is in `CHANGELOG.md`.

## Where it comes from

The original is part of the game's sources, whose tests run it. This repository is a copy that follows it.
