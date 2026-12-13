# Place Little Bird on a cooked map

## Launch option (no Game.ini)

Add `?LittleBirdPad=X,Y,Z,Yaw` to the map URL, next to the mutator. Separate several pads with `;`.

```text
open YourMap?Scenario=Scenario_YourMap_Checkpoint_Security?Mutators=LittleBird?LittleBirdPad=1200,-2400,300,90
open YourMap?Scenario=Scenario_YourMap_Checkpoint_Security?Mutators=LittleBird?LittleBirdPad=1200,-2400,300,90;3900,-2400,300,90
```

In a local game, type the `open` line in the console. On a dedicated server, append the options to the map URL in the launch line. Linux shells need the URL in quotes because of `?` and `;`. The option belongs to that map load only: a map change without it falls back to Game.ini, markers or automatic placement. Use no spaces in the value.

The mutator reads `GameModeBase.OptionsString` with `ParseOption(Options, "LittleBirdPad")` at round start. A non-empty value uses only those pads and ignores the Game.ini list, `LittleBird.Spawn` markers and automatic placement. Each row is checked like a Game.ini row (four numeric fields, |value| < 1,048,576). The spawners keep the exact XYZ and yaw and retry while blocked. Little Birds already placed by the map author remain.

## Game.ini

Load LittleBird on the server and enable the `LittleBird` mutator. In the server's `Insurgency/Saved/Config/WindowsServer/Game.ini` or `Insurgency/Saved/Config/LinuxServer/Game.ini`, add one `+Pads` line for each pad. Restart the server after editing the file.

```ini
[/LittleBird/Mutators/BP_Mutator_LittleBird.BP_Mutator_LittleBird_C]
+Pads=Scenario_YourMap_Checkpoint_Security,1200,-2400,300,90
+Pads=Scenario_YourMap_Checkpoint_Security,3900,-2400,300,90
```

Each line takes `MapOrScenario,X,Y,Z,Yaw`. Replace the example scenario and coordinates. The internal level name applies the row to every scenario on that map. A full scenario name limits it to that scenario. Coordinates are Unreal world centimetres and yaw is in degrees. Use a flat pad with room for the rotor, and set Z just above the surface. If the player location overlay is available in your game settings, enable it and walk to the pad to get a starting coordinate. Check the height against the pad surface during the test. [Sandstorm coordinate workflow](https://mod.io/g/insurgencysandstorm/m/vehicle-insertion)

When the list has entries, the mutator uses the rows that match the current map or scenario. It skips invalid rows and preserves the supplied position and heading. If a pad is blocked, the spawner retries during the round. With an empty list, or when no row matches the current map or scenario, the mutator uses map-authored `LittleBird.Spawn` markers or the automatic pad search (since 2026-12-04; older builds placed nothing on unlisted maps).

Game.ini `+Pads` lines most likely replace the pad list shipped in the mod rather than adding to it, which is how Unreal loads config arrays. This has not been tested on a server. To keep the shipped pads (see [pads.csv](pads.csv)) and add more, copy those rows into Game.ini too. Any Little Birds already placed by the map author remain in the level.

Test on a dedicated server by confirming placement on a listed scenario, switching to an unlisted scenario, and checking that round reset leaves one aircraft per configured pad. Dedicated-server validation is pending.

## Rearming at the spawn pad

Each Little Bird remembers its actual location when it begins play on the server and uses that location as its own rearm pad. This works for direct map placement, a placed spawner, and all mutator placement methods. A directly placed aircraft can rearm with or without the mutator.

Land within 6 m horizontally and 2 m vertically of the remembered location and come to a stop. After two consecutive one-second checks confirm static ground contact and the guns have stopped firing, the server starts replenishing the gun ammunition. The cockpit ammo bar reflects the refill, and the total is capped at the aircraft's `GunAmmoMax`.

The spawner projects a yellow **REARM** ring where it finds suitable static ground within 2 m vertically of the pad. It places one marker per resolved pad and keeps it visible when the helicopter leaves or respawns. In a group of pads, use the ring at the spot where your aircraft originally spawned.

The same pad replenishes one rocket per second, up to 14. The cockpit **RKT** count updates alongside the gun bar. Rocket refill can continue with the guns full or with gun replenishment disabled.

In `BP_LittleBirdPilotable`, set the integer `RefilAmmoPerSecond` in Class Defaults for all newly spawned Little Birds. The current editor default is 200 rounds per second and 0 disables gun refill. Map authors can also override the rate in the Details panel for a placed aircraft. Cook LittleBird after saving a different class default.

## Automatic placement settings (Game.ini)

The standalone editor source includes these settings. Cook the plugin in the Sandstorm Mod Editor to use it on a server.

With the `LittleBird` mutator enabled, the server uses automatic placement when the launch URL has no `LittleBirdPad` value, no `Pads` row matches the current map or scenario, and the map has no `LittleBird.Spawn` markers, spawners or placed Little Birds. The spawner waits for a living player on an eligible team during an active round before searching. Admins can tune it in the same section as the pads.

```ini
[/LittleBird/Mutators/BP_Mutator_LittleBird.BP_Mutator_LittleBird_C]
AutoFindCount=2
TeamId=-1
SearchRadius=6000
```

| Key | Default | Use |
| --- | --- | --- |
| `AutoFindCount` | 1 | Number of aircraft the automatic search places, 0–8. `0` turns automatic placement off, so only pads and markers produce aircraft. |
| `TeamId` | -1 | Team whose first living player is the search centre. `-1` accepts any team. Boarding stays open to every team. |
| `SearchRadius` | 6000 | Search radius in centimetres around that player, clamped to 1000–20000. |

Each automatic spot keeps 16 m from other found spots and from every Little Bird already present. The spawner checks up to 530 points, nearest first, on a staggered grid with roughly 5 m spacing between 15 and 60 m at the default radius. The grid scales with `SearchRadius`. It looks for flat ground within 10 m above or below the player, with open sky and a clear 13 × 13 m area. The search can select spots outside the playable boundary. If all candidates fail, that spawner stays idle for the match. Dedicated-server validation is pending.

Automatic spawners take turns. The active spawner checks one candidate and schedules its next check 30 ms later. A full scan can take about 18 seconds at 30 server ticks per second. It ends as soon as the spawner finds a suitable site. Other automatic spawners wait while the current one searches. Between active rounds, the current scan pauses and retains its progress.

## Playable airspace

Sandstorm tracks whether each soldier is outside the map's `PlayableArea` volumes, including soldiers seated in Little Bird. Crossing the top or a side of the volumes can trigger the return-to-playable-area countdown. The updated Little Bird mutator expands those volumes when enabled.

```text
-Mutators=LittleBird
```

For map travel that uses a URL option, set `?Mutators=LittleBird`. Enable the mutator even on a map with a directly placed Little Bird. A directly placed aircraft on its own uses the map's authored boundaries. For server play, use a package cooked from the updated editor asset.

The change applies to everyone on the map, including players on foot. During initialization, the mutator sets the game mode's `Allow Restricted Areas` flag to false. On the first round start, `ExpandPlayableAirspace` adds `(10, 10, 100)` to the world scale of each registered playable brush and removes the registered restricted-area actors. A brush at scale `(1, 1, 1)` becomes `(11, 11, 101)`. These scale offsets match the checked-in Apache mutator defaults. [Reviewed Apache Blueprint](https://github.com/yisi33124/Insurgency-Sandstorm-Flyable-AH64-Apache/blob/368697b8095bf23b2e90a01780579db47c3c909b/Content/Mutators/BP_EverywherePlayableHeli.uasset)

On a scenario where players reported the countdown, check the pilot and a passenger above the old ceiling and beyond a side boundary. Repeat after a round reset and check the on-foot rules.

## Inactivity kicks

Sandstorm's idle check is separate from the playable-area countdown. On a dedicated server, a native driver or passenger seat refreshes its player's movement timestamp while the vehicle reports nonzero `GetVelocity()`. The Apache gets that velocity through its physics-driven flight. [Apache aircraft Blueprint](https://github.com/yisi33124/Insurgency-Sandstorm-Flyable-AH64-Apache/blob/368697b8095bf23b2e90a01780579db47c3c909b/Content/ah64/BP_AH64_Player.uasset)

The updated Little Bird measures the aircraft's displacement each flight tick and reports the resulting velocity to its native movement component on dedicated servers. The normal idle rules still apply when the aircraft is stationary. The editor check confirmed that Sandstorm reads this velocity. Verify a moving pilot and passenger beyond the configured idle limit, then check a stationary passenger and an idle player on foot.

## Existing Sandstorm examples

Moot1n's **Controllable Helicopter** documents `Game.ini` settings for its Blueprint mutators. A Gateway community example uses the **Custom Objects** mutator with that helicopter's class path and per-scenario coordinates. Little Bird's own mutator takes the scenario and pad coordinates directly. [Controllable Helicopter source and setup](https://github.com/Moot1n/Insurgency-Sandstorm-Controllable-Helicopter) · [Gateway example](https://mod.io/g/insurgencysandstorm/m/gateway)
