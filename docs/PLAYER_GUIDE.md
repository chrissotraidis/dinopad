# DinoPad player guide

How to get, install and play DinoPad. The [README](../README.md) has the short version.

<p align="center">
  <img src="evidence/2026-08-19/ipad-gameplay/temple-exploration.png" width="100%" alt="Krystal exploring a temple in Restored Adventure on a physical iPad">
</p>

## Gameplay

<p align="center">
  <img src="evidence/2026-08-19/ipad-gameplay/story-scene.png" width="48%" alt="A Restored Adventure story scene running on a physical iPad">
  <img src="evidence/2026-08-19/ipad-gameplay/warp-crystal.png" width="48%" alt="Krystal collecting a Warp Crystal in Restored Adventure on a physical iPad">
</p>
<p align="center">
  <img src="evidence/2026-08-19/ipad-gameplay/rooftop-encounter.png" width="48%" alt="A rooftop encounter in Restored Adventure on a physical iPad">
  <img src="evidence/2026-08-19/ipad-gameplay/snowhorn-encounter.png" width="48%" alt="Krystal meeting a SnowHorn in Restored Adventure on a physical iPad">
</p>

Captured from Restored Adventure running natively on a physical iPad with a
locally supplied copy of the game. DinoPad does not include or distribute game
data.

## Current experience

The private Restored build presents two isolated ways to explore the prototype:

- **Restored Adventure** is the recommended path. It uses the pinned DinoMod
  Enhanced restoration through statically linked, no-write dispatch.
- **Prototype Mode** is the archival path. It preserves the original incomplete
  experience and requires an explicit warning before launch.

The base edition exposes only Prototype Mode. In a private Restored build,
both modes keep separate saves and settings. On iPhone and iPad, DinoPad opens
with a native launcher and Files-based ROM importer, then provides touch
controls, controller handoff, a persistent `•••` menu, layout editing,
settings, ROM management, diagnostics, and quit-to-home. The macOS app uses the
same mode policy with a native launcher plus keyboard and controller support.

## Playing DinoPad

**No Mac? Build it on a Windows PC (experimental).** PadMint 0.5.27 or newer
builds DinoPad for iPhone or iPad on Windows 11 (x64 or ARM64) from your own
Dinosaur Planet ROM. Install Visual Studio 2022 Build Tools with **Desktop development with
C++**, then choose DinoPad in PadMint. PadMint downloads the game-free DinoPad app
from this release and adds the game code it builds from your file on your PC;
nothing of yours is uploaded. The Mac build is unchanged. This Windows route is
new: builds pass on Windows 11 ARM64, but a Windows-built copy has not yet been
played on a device. GitHub's Mac can't build DinoPad, because that would mean
uploading your game file. Details: [portable module](PORTABLE_MODULE.md).

On an Apple Silicon Mac with Xcode and `brew install cmake ninja xdelta ripgrep`, download
[PadMint](https://github.com/chrissotraidis/padmint/releases/latest), unzip it,
double-click `PadMint.command`, choose DinoPad and pick your supported
*Dinosaur Planet* dump. PadMint builds the DinoPad base edition from this
repository's [latest release](https://github.com/chrissotraidis/dinopad/releases/latest)
and saves an unsigned IPA in your Downloads folder. Install it with AltStore
Classic, SideStore or Sideloadly. The IPA contains code translated from your
dump: it is yours alone; never share it.

After installation:

1. Put your supported *Dinosaur Planet* dump in Files, iCloud Drive, or another
   location visible to the Apple file picker.
2. Launch DinoPad and select the dump when prompted. The expected original file
   is commonly named **`rom`** with no extension. Do **not** select
   **`rom_crack.z64`**.
3. DinoPad verifies and privately imports the file. A renamed, modified, or
   wrong-revision image is rejected.
4. From DinoPad Home, choose **Start Dinosaur Planet**, acknowledge the archival
   warning, and play. The public app has no Restored Adventure selector.

The imported ROM, saves, settings, and touch layouts remain in DinoPad's private
app container. Updating the same bundle in place is intended to preserve that
container; deleting the app deletes its local data, so back up anything
important before removing it.

### Restored Adventure: private self-build

The base edition cannot be converted to Restored Adventure by importing an
`.nrm` file. Users who obtain DinoMod Enhanced **v0.9.3** from its
[official project](https://github.com/EoinODoodles/dinomod-enhanced-recompiled)
can make a private Restored build from source with the
[private Restored build steps](BUILDING.md#restored-adventure-private-self-build).

### Required game dump (exact build)

DinoPad supports only the original, unmodified **December 1, 2000** prototype
build. The supported dump identifies itself as `DINO PLANET`, game code
`NDPE`, revision 0, and is exactly 64 MiB (67,108,864 bytes).

The original big-endian dump used by the upstream project is conventionally
named **`rom`** with no filename extension. Some reference sets place a
modified **`rom_crack.z64`** beside it; **do not select `rom_crack.z64`**.
DinoPad requires the original `rom` data and deliberately rejects that patched
emulator/flash-cart image.

To verify a copy without sharing it, calculate the MD5 of the original
big-endian file. The supported fingerprint is:

```text
49f7bb346ade39d1915c22e090ffd748
```

DinoPad also accepts `.z64`, `.v64`, and `.n64` byte orders whose normalized
data matches that fingerprint; the filename itself is not trusted. DinoPad
normalizes and validates the selected file locally, then stores the accepted
copy only in private app storage. This project does not provide or link to
game-data downloads.

## Controls

Xbox-style controllers use the ordinary N64 layout: left stick moves, the
south face button is A, the west face button is B, the triggers provide Z/R,
the left bumper is L, the right stick provides the C buttons, and Menu is
Start. iPhone and iPad additionally provide independent, editable touch
layouts that hide automatically while a usable controller is connected. The
three-dot menu keeps **Show Touch Controls**, which brings them back with the
controller still connected, and **Auto-hide Touch Controls with Controller**,
which is on until you turn it off.
On touch screens, holding Z for half a second locks targeting until the next Z
tap; **Settings & Status > Hold Z to Lock Targeting** can disable that behavior.

The default macOS keyboard and mouse layout is:

| N64 input | macOS default |
|---|---|
| Analog stick | `W` `A` `S` `D` |
| A / B | Left click or `Space` / right click or `X` |
| Z | Left or right `Shift` |
| C buttons | `Q` left, `E` right, `R` up, `F` down |
| D-pad | Arrow keys |
| L / R | `Z` / `C` |
| Start | `Escape` or `` ` `` |
| DinoPad settings menu | `Tab` |
| Fullscreen | `F11` or `Option`+`Return` |

Bindings remain editable in the in-game controls screen. Existing development
profiles keep their saved bindings until **Reset Keyboard Bindings** is used.
