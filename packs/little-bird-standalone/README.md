# Pilotable Little Bird

Editable standalone plugin for Sandstorm Mod Editor (UE 4.27.2).

Download the [Editor ZIP (2026-12-25)](https://github.com/jj4436746745/insurgency-sandstorm-community-assets/releases/tag/little-bird-standalone-editor-2026-12-25) and extract it, or clone the repository and run `git lfs pull`.

## Place a Little Bird in the Sandstorm SDK

1. Close the editor. Copy `LittleBird/` into `SandstormEditor/Insurgency/Mods/`, keeping `LittleBird.uplugin` and `Content/` together.
2. In the Content Browser, open **LittleBird Content**. Drag `BP_LittleBirdSpawner` into a loaded scenario level, with its +X axis pointing down the intended departure path. Leave **Auto Find** off for a fixed pad. It spawns one Little Bird when the round is running and replaces it if the game removes it on round reset.
3. For direct placement, use `BP_LittleBirdPilotable` and clear **Despawn on Round Reset** on the placed instance. Leave enough room to board and take off.

A directly placed Little Bird remembers its placed location at the start of play and uses it as its rearm pad. The aircraft handles rearming on the server, so direct placement works with or without the mutator. Use the updated aircraft Blueprint in the map cook. Set `RefilAmmoPerSecond` on the placed instance to override the class default. [Rearm behavior and settings](SERVER-PLACEMENT.md#rearming-at-the-spawn-pad)

## Flight controls and cockpit displays

At a hover, use **A/D** to turn in place and **Q/E** to move sideways. As forward speed increases, both pairs of keys help bank the aircraft into turns. Release **W** to coast or press **S** to brake. Holding **S** after slowing down puts the aircraft into reverse. Passengers reduce acceleration and climb rate. During forward flight, A/D progressively commands 30° at 54 km/h, 40° at 126 km/h, 45° at 150 km/h and 50° at 180 km/h. The flight model accounts for the higher lateral acceleration and additional altitude loss during steep turns, with greater sink when carrying passengers.

The guns and rockets share the same aim point. The pilot sees two illuminated reflex rings on the cockpit sight, and chase view uses a single ring. The cockpit panel and sight share the local pilot’s mount for stable alignment during banks. The aircraft’s `AimAngle` defaults to 15° down and also sets the thermal camera’s angle. The left display shows attitude and the right display shows a simulated white-hot view. Objects appear about twice as large on the display as they do through the canopy. Flames and explosions can appear white-hot, and smoke can obscure them.

If your map uses custom depth effects, check how they interact with `BP_LittleBirdThermalMarker`. While the pilot’s display camera is active, the component enables custom depth on character meshes and sets their stencil value to `77`. The thermal material uses scene depth to hide characters behind cover.

## Give the server mutator exact pads

Place a `TargetPoint` at each pad with the actor tag `LittleBird.Spawn`. The server can use the tagged points with the cooked LittleBird mod and its mutator. This method requires only a stock TargetPoint in the map. Server admins can also set exact coordinates for cooked maps using [the Game.ini placement guide](SERVER-PLACEMENT.md). The plugin includes [19 preset pads](pads.csv). When no preset or configured pad matches, the mutator looks for tagged pads, then tries automatic placement if there are no pre-placed Little Birds.

The mutator launch name is expected to be `LittleBird`. Confirm discovery and spawning in the game before distributing the cooked mod. [Sandstorm Server Admin Guide](https://mod.io/g/insurgencysandstorm/r/server-admin-guide)

The aircraft uses stock Sandstorm SDK dependencies. The original Little Bird aircraft assets retain their [CC0 dedication](LICENSE).
