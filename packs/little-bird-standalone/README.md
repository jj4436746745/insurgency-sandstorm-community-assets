# Pilotable Little Bird

Editable standalone plugin for Sandstorm Mod Editor (UE 4.27.2).

Run `git lfs pull` after cloning the repository to retrieve the Unreal packages.

## Place a Little Bird in the Sandstorm SDK

1. Close the editor. Copy `LittleBird/` into `SandstormEditor/Insurgency/Mods/`, keeping `LittleBird.uplugin` and `Content/` together.
2. In the Content Browser, open **LittleBird Content**. Drag `BP_LittleBirdSpawner` into a loaded scenario level, with its +X axis pointing down the intended departure path. Leave **Auto Find** off for a fixed pad. It spawns one Little Bird when the round is running and replaces it if the game removes it on round reset.
3. For direct placement, use `BP_LittleBirdPilotable` and clear **Despawn on Round Reset** on the placed instance. Leave enough room to board and take off.

## Give the server mutator exact pads

Place a `TargetPoint` at each pad with the actor tag `LittleBird.Spawn`. The server can use the tagged points with the cooked LittleBird mod and its mutator. This method requires only a stock TargetPoint in the map. Server admins can also set exact coordinates for cooked maps using [the Game.ini placement guide](SERVER-PLACEMENT.md). With an empty server pad list and no tagged pads or pre-placed Little Birds, the mutator tries to place one aircraft near a living player if it finds open ground.

The mutator launch name is expected to be `LittleBird`. Confirm discovery and spawning in the game before distributing the cooked mod. [Sandstorm Server Admin Guide](https://mod.io/g/insurgencysandstorm/r/server-admin-guide)

The aircraft uses stock Sandstorm SDK dependencies. The original Little Bird aircraft assets retain their [CC0 dedication](LICENSE).
