# ModernGekko

## About this fork

This is Vyzroh's fork of [ExpansionPak/ModernGekko](https://github.com/ExpansionPak/ModernGekko), used by the [Super Mario Galaxy 2 recomp](https://github.com/Vyzroh/smg2-recomp). Its changes are on the `smg2-native` branch. They differ from upstream in these ways:

- **Dolphin comes from a fork.** `vendor/dolphin` points at [Vyzroh/RecompCore](https://github.com/Vyzroh/RecompCore) (`smg2-native`), which carries the emulator-free CPU core. See that repository's README for its changes.
- **Missing native code stops the game.** A run that reaches code the native module lacks returns `MissingNativeCode` with the stop message, instead of emulating that code.
- **No host-call handler without mods.** When no mods are loaded, the static-recomp core gets no host-call handler. This skips an address lookup on every dispatch and lets modules use direct calls between chunks. With mods loaded nothing changes.
- **Automation additions** (`--automation-dir`):
  - `command=fifo_record`, with `path=` and `frames=1..36000`, saves a Dolphin FIFO log. It also saves `<path>.counts.txt` with Dolphin's per-frame primitive, vertex, vertex byte and EFB copy counts.
  - Pad fields `wii_shake=` and `nunchuk_shake=`, from 0 to 1, shake the Wii Remote or Nunchuk.
- **FIFO playback.** `RuntimeConfig::fifo_playback_path` plays a `.dff` through Dolphin's FifoPlayer at 1x and saves one image per log frame. `Dump/Frames/fifo_frames.txt` maps each image to its log frame. These images are the reference for the native renderer.


A runtime for GameCube/Wii recomps.

## Code mods

The runner loads code mods from `Mods` beside the executable and from `<user-dir>/Mods` by default. It accepts package directories named `<id>.mgm` containing `mod.so`, `mod.dll`, or `mod.dylib`, and development libraries named `<id>.mgm.so`, `<id>.mgm.dll`, or `<id>.mgm.dylib`. Use `--mods <directory>` for another location or `--no-mods` to disable loading.

The mod ABI supports dependency ordering, minimum versions, optional dependencies, imports and exports, entry and return hooks, normal and forced function patches, events and callbacks, load callbacks, and exact disc/CPU ABI validation. Netplay fingerprints include every loaded package binary and its filename.

DolRecomp's optional MAP input emits named address constants for code mods. Literal addresses remain supported when a game has no MAP file. See `mod-template` for a minimal package.

## Credits

SpecialK / aharonahdoot - RecompCore (referenced heavily)

The Dolphin Team - Foundation of this repo

Literally God / MrPoloGit - Making the Recomp template and adding MacOS support

Please contact me if your name is missing and you contributed something!

## Hall of Fame
binsento - Super Mario Sunshine & Super Smash Bros. Brawl recomp

MOOMAN - 007 AUF

me (Hyperway) Luigi's Mansion & Kirby Wii

Literally God / MrPoloGit - Super Smash Bros. Melee

Contact me to be added to the Hall of Fame
