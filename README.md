# Radar Missile Control

A BepInEx 5/Harmony mod for Nuclear Option 0.35.2 that lets the host configure two radar-missile presets: what they affect and the gameplay values each preset applies.

## Exact scope

The mod recognizes missiles by Nuclear Option's `SARHSeeker` and `ARHSeeker` components, not by weapon names. The host can independently select SARH and ARH, then select any combination of:

- AI launcher -> Player target
- AI launcher -> AI target
- Player launcher -> AI target
- Player launcher -> Player target

The safe default remains SARH + ARH and AI -> Player only, so human-fired missiles remain vanilla unless the host explicitly enables a player-launch route. ARAD/ARM, IR, laser, optical, inertial, and ballistic missile types are never changed.

## Presets

- `Vanilla`: makes no gameplay changes while leaving the plugin loaded.
- `Preset 1`: defaults to 50% values for SARH+ARH missiles on AI-to-player engagements.
- `Preset 2`: defaults to zero on every slider (off) and uses the same controls.

Both presets independently store the same missile types, engagement routes, and tuning values. Neither preset has a hidden effect or special behavior. F8 only selects `VANILLA`, `PRESET 1`, or `PRESET 2`. Warhead damage remains vanilla.

Only the authoritative host/server controls gameplay. Press `F7` to edit Preset 1 or Preset 2, then use `Apply & Save`. Press `F8` to cycle `VANILLA` -> `PRESET 1` -> `PRESET 2` -> `VANILLA`. Client control attempts are rejected with an on-screen notice. All settings and shortcuts are stored in:

```text
BepInEx\config\blacknight2u.sarhcontrol.cfg
```

## NOMM and local installation

The package contains a `meta.json` for NOMM. Extract the package into:

```text
Nuclear Option\BepInEx\plugins\blacknight2u.sarhcontrol\
```

NOMM can enable or disable the whole plugin. Changes made through NOMM take effect the next time the game starts; the host's `F7` panel and `F8` preset cycle work live after the plugin has loaded.

## Toggle text

- F8 shows `RADAR CONTROL: VANILLA`, `RADAR CONTROL: PRESET 1`, or `RADAR CONTROL: PRESET 2` as a centered line for about 3.5 seconds; there is no permanent status display.
- Modded clients see the same line when the host changes the active preset.

## Multiplayer

Only the host or dedicated server applies gameplay changes. Clients announce the plugin to the server, and the server sends the active F8 preset only to those modded clients for the transient status line. Missile selection, engagement routes, and tuning values remain authoritative host-side state.

For synchronized notices, the host/server and participating clients should all run the same plugin version.

## Build

Prerequisites:

- Nuclear Option installed through Steam
- BepInEx 5 installed in the game folder
- .NET SDK 9 or newer

Run:

```powershell
.\scripts\Build-Package.ps1
```

The NOMM-ready archive is written to `artifacts/SARHControl-v<version>.zip`.

Game updates can change internal type or field names. Rebuild and retest against the current `Assembly-CSharp.dll` after a Nuclear Option update.
