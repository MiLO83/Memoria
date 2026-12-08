# FFIX3DVR runtime integration

This is an unofficial, experimental fork of [Albeoris/Memoria](https://github.com/Albeoris/Memoria). The `ffix3dvr` branch starts at Canary commit `8886a2339de5c2c489ed5f1bcf90efdcad92c8f5` (2026-12-06). It contains the rendering hooks and renderer used by [FFIX3DVR 0.3.0 Preview 1](https://github.com/MiLO83/FFIX3DVR/releases/tag/v0.3.0-preview.1).

## Install

Download the installer from the linked FFIX3DVR release, extract the entire ZIP, close the game/launcher, and run `Install-FFIX3DVR.cmd`. The installer bundles the pinned official Canary patcher, applies our runtime delta, installs 674 field depth/camera/walkmesh sets, enables the mod, and disables automatic Memoria update checks. Game ownership and the supported Windows Steam binaries are required. The binary-integrity gate allows Memoria and ordinary mod assets; it is not proof of ownership or tamper-proof DRM.

The [FFIX3DVR repository](https://github.com/MiLO83/FFIX3DVR) remains the home for depth datasets, installer packaging and regression tests. Native FMVs are duplicated into both SBS eyes without depth displacement. Unused FMV depth streams are excluded from the installer and preserved in the separate dataset release. In-game movie transitions, headset presentation and full gameplay validation remain outstanding.

## Changes from Canary

- `Assembly-CSharp/Memoria/FF9DepthVR/FF9DepthVRFieldRenderer.cs`: field renderer, SBS cameras/input, native movie stereo, activation and binary-integrity gates.
- Engine hooks in field initialization/update, SPS, UI projection/input, movie lifecycle and the Assembly-CSharp project.
- Enable the named FF9DepthVR mod with a valid manifest to activate hooks; disable it and restart for stock rendering.

Assets remain a normal Memoria mod folder. The engine hooks still require this custom runtime because stock Memoria does not expose all the necessary rendering extension points. The fork retains upstream's MIT license and third-party notices; upstream Memoria is credited to its contributors. FFIX3DVR integration is by MiLO83 + Cody.

## Build the release runtime

The upstream Visual Studio solution build instructions remain in the root README. To reproduce the DLL used by the installer, use Python 3 and .NET SDK 10 with the owner's game references and dependencies installed by the bundled official Canary patcher. The helper only writes to the requested output directory; it does not install into the game.

```sh
python3 FFIX3DVR/build_runtime.py \
  --official-managed "/path/to/official-canary/x64/FF9_Data/Managed" \
  --game-managed "/path/to/Steam/FINAL FANTASY IX/x64/FF9_Data/Managed" \
  --output "/path/to/build/ffix3dvr"
```

`--official-managed` must contain the unmodified pinned Canary `Assembly-CSharp.dll` and its official dependencies. Use a separate clean Canary installation or a copy taken before installing the FFIX3DVR runtime patch. The helper verifies its base SHA256 and preserves assembly version `1.1.9836.21304`. The source branch must descend from the pinned Canary commit. Original game binaries are not included in this fork.

Expected released DLL SHA256:
`9c3724473e35fd9d36f728e6385dad720c9bba805f303a0145f5ef5b4e55e2c8`

For installer creation and tests, use the [FFIX3DVR tooling](https://github.com/MiLO83/FFIX3DVR/tree/codex/first-field-splat-poc/tools). The existing installer builder expects a prepared checkout at the pinned Canary commit; it is not a generic fork-branch build tool. Use the helper above for this branch. Do not distribute raw game-derived DLLs: the installer distributes a hash-locked runtime delta instead.

## Upstream updates

Keep `main` available for upstream history and develop this integration on `ffix3dvr`. Review and test new Canary changes before merging them; do not make the runtime installer follow a moving tag automatically. This fork does not imply upstream endorsement, and no upstream pull request is part of this publication.
