# Investigation notes

## After a game update

`scripts/Build-Package.ps1` runs `scripts/Test-GameCompatibility.ps1` before it packages anything. The script reads the game's assemblies without running them and checks:

- the seven Harmony targets and the arguments each hook takes: `SARHSeeker.Initialize`, `SARHSeeker.Seek`, `SARHSeeker.GetTrackingStrength`, `ARHSeeker.Initialize`, `ARHSeeker.Seek`, `ARHSeeker.GetRadarReturn` and `Missile.SetAimpoint`;
- the ten fields the mod reads by reflection: the seeker's missile and target, SARH/ARH lock persistence and jam tolerance, the ARH scan time, the missile's motor array, and motor thrust and top speed;
- every game and network member the compiled DLL references.

The report is written to `artifacts/compatibility/game-api.json`; any failure stops the packaging.

## Game flow

1. SARH missiles use `SARHSeeker` and active-radar missiles use `ARHSeeker`; their seeker type strings are `SARH` and `ARH`.
2. Both seeker `Initialize(Unit target, GlobalPosition aimpoint)` methods receive the intended target after `Missile.owner` is resolved.
3. A human-controlled aircraft is identified by `Aircraft.Player != null`.
4. `SARHSeeker.GetTrackingStrength(Unit)` calculates radar tracking strength; `lockPersistence` and `jamTolerance` store seeker persistence and resistance to jamming.
5. `ARHSeeker.GetRadarReturn()` performs a fresh onboard-radar scan every 0.5 seconds and otherwise returns its cached strength. Its corresponding fields are `lockPerseverance` and `jamTolerance`.
6. `Missile` stores its private motor array in `motors`; each motor exposes `thrust` and `topSpeed` fields used by the authoritative flight simulation.
7. Both seekers supply guidance through `Missile.SetAimpoint(GlobalPosition, Vector3)`, which provides a narrow point for adding aim error only to registered affected missiles.
8. Both seeker `Seek()` methods are called from the authoritative missile simulation and are narrow hooks for applying or restoring the selected preset.

## Chosen behavior

- The host selects SARH and/or ARH plus any combination of AI/Player launcher-to-target routes independently for Preset 1 and Preset 2. Scope defaults remain SARH + ARH and AI -> Player only.
- Both presets use the same code and independently scale tracking strength, lock persistence, jam tolerance, motor thrust, and motor top-speed limits from 0-100% of vanilla.
- Both presets add configurable moving aim error from 0-10% of remaining range, clamped to 25-400 meters.
- Preset 1 defaults to 50% for the five remaining-strength values and 4% aim error. Preset 2 defaults to zero for every slider, providing the visible user-configured off preset without hidden behavior.
- The host `F7` panel stages and applies settings; `F8` cycles `VANILLA` -> `PRESET 1` -> `PRESET 2` -> `VANILLA`. Leaving an active preset or deselecting a route restores original seeker and motor values for an affected missile already airborne.
- Player-launched SARH/ARH missiles remain unchanged by default but can be selected explicitly. Every other seeker type is unchanged.
- `NetworkManagerNuclearOption.i.Server.Active` is the authority check; client gameplay patches are no-ops.
- Mirage hello/status messages use manually registered compact serializers and synchronize only the active preset to modded clients for F8 notices.
- The client hello is an opt-in handshake, so the server sends status only to clients known to have the plugin.
- ARH return strength is scaled only on fresh 0.5-second scans so the cached signal is not repeatedly scaled every frame.
- The host-only IMGUI panel uses staged Apply/Revert/Defaults behavior. F8 does not discard staged edits. Preset status text remains transient and appears only for actual F8 changes, not slider edits or initial synchronization.

The project references the locally installed game and BepInEx assemblies but does not redistribute them.
