# Pilotable Little Bird

Editable standalone plugin for Sandstorm Mod Editor (UE 4.27.2).

Download the [December 13 editor ZIP](https://github.com/jj4436746745/insurgency-sandstorm-community-assets/releases/tag/little-bird-standalone-editor-2026-12-13) and extract it, or clone the repository and run `git lfs pull`.

## Place a Little Bird in the Sandstorm SDK

1. Close the editor. Copy `LittleBird/` into `SandstormEditor/Insurgency/Mods/`, keeping `LittleBird.uplugin` and `Content/` together.
2. In the Content Browser, open **LittleBird Content**. Drag `BP_LittleBirdSpawner` into a loaded scenario level, with its +X axis pointing down the intended departure path. Leave **Auto Find** off for a fixed pad. It spawns one Little Bird when the round is running and replaces it if the game removes it on round reset.
3. For direct placement, use `BP_LittleBirdPilotable` and clear **Despawn on Round Reset** on the placed instance. Leave enough room to board and take off.

A directly placed Little Bird remembers its placed location at the start of play and uses it as its rearm pad. The aircraft handles rearming on the server, so direct placement works with or without the mutator. Use the updated aircraft Blueprint in the map cook. Set `RefilAmmoPerSecond` on the placed instance to override the class default. [Rearm behavior and settings](SERVER-PLACEMENT.md#rearming-at-the-spawn-pad)

## Give the server mutator exact pads

Place a `TargetPoint` at each pad with the actor tag `LittleBird.Spawn`. The server can use the tagged points with the cooked LittleBird mod and its mutator. This method requires only a stock TargetPoint in the map. Server admins can also set exact coordinates for cooked maps using [the Game.ini placement guide](SERVER-PLACEMENT.md). The plugin includes [16 preset pads](pads.csv). When no preset or configured pad matches, the mutator looks for tagged pads, then tries automatic placement if there are no pre-placed Little Birds.

The mutator launch name is expected to be `LittleBird`. Confirm discovery and spawning in the game before distributing the cooked mod. [Sandstorm Server Admin Guide](https://mod.io/g/insurgencysandstorm/r/server-admin-guide)

The aircraft uses stock Sandstorm SDK dependencies. The original Little Bird aircraft assets retain their [CC0 dedication](LICENSE).
