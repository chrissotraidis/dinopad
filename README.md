# DinoPad

<p align="center">
  <img src="apple/app/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" width="128" height="128" alt="DinoPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 15+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="macOS 11+ on Apple Silicon" src="https://img.shields.io/badge/macOS-11%2B%20Apple%20Silicon-0A84FF?logo=apple">
  <img alt="RT64 on Metal" src="https://img.shields.io/badge/renderer-RT64%20on%20Metal-5E5CE6">
  <img alt="Statically recompiled game code" src="https://img.shields.io/badge/game%20code-static%20recompilation-FF9F0A">
  <img alt="In development" src="https://img.shields.io/badge/status-development-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build DinoPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the DinoPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**The December 2000 *Dinosaur Planet* prototype as a native app for iPhone, iPad and Apple Silicon Mac, built directly on the work of the recompilation community.**
DinoPad brings a ROM-import flow, a native home screen, complete N64 touch
controls, controller support, settings, diagnostics and separate saves to the
*Dinosaur Planet* static-recompilation stack. It is not an emulator, does not use
JIT compilation, and does not download or execute game or mod code at runtime.

> [!WARNING]
> **The DinoPad base edition that PadMint builds contains Prototype Mode only.** It does not
> contain DinoMod Enhanced or Restored Adventure because DinoMod redistribution
> permission has not been granted. Screenshots of Restored Adventure in this
> repository document private development work; they are not features of the base
> edition.

> [!IMPORTANT]
> **DinoPad is an Apple-platform integration of
> [Dinosaur Planet: Recompiled](https://github.com/DinosaurPlanetRecomp/dino-recomp),
> not an independent reimplementation of its work.** The game-specific static
> recompilation and core integration come from that project. Restored Adventure
> uses work from
> [DinoMod Enhanced](https://github.com/EoinODoodles/dinomod-enhanced-recompiled).
> DinoPad's contribution is the native macOS/iOS/iPadOS application layer,
> Apple portability work, product experience, touch controls, lifecycle and
> packaging integration. Every upstream project retains its
> authorship, license, and rights boundary.

The core technology is [N64Recomp](https://github.com/N64Recomp/N64Recomp),
[N64ModernRuntime](https://github.com/N64Recomp/N64ModernRuntime) and the
[RT64](https://github.com/rt64/rt64) renderer with its Metal backend, inherited
through Dinosaur Planet: Recompiled. [PaperPad](https://github.com/chrissotraidis/paperpad)
supplied proven Apple-product patterns. See [credits and Apple platform history](docs/UPSTREAM.md#8-credits-and-apple-platform-history)
and [what DinoPad adds](docs/ARCHITECTURE.md#14-what-dinopad-adds).

> [!NOTE]
> **AI disclosure:** DinoPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns DinoPad's workflow, not the authorship of its upstream projects.

<a id="playing-dinopad"></a>
## Get DinoPad

Releases publish no playable app, because DinoPad contains code translated from
the game. [PadMint](https://github.com/chrissotraidis/padmint) makes your own base
edition from your own dump.

You need the original, unmodified **December 1, 2000** prototype dump: game code
`NDPE`, revision 0, exactly 64 MiB, MD5 `49f7bb346ade39d1915c22e090ffd748`.
The original file is commonly named **`rom`** with no extension. Do **not** select
**`rom_crack.z64`**. `.z64`, `.v64` and `.n64` byte orders of the same data
also work. See the [full dump requirements](docs/PLAYER_GUIDE.md#required-game-dump-exact-build).

**On an Apple Silicon Mac:** install Xcode and run `brew install cmake ninja xdelta ripgrep`.
Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest), unzip
it, double-click `PadMint.command`, choose DinoPad and pick your dump. PadMint
builds the base edition from this repository's
[latest release](https://github.com/chrissotraidis/dinopad/releases/latest) and saves
an unsigned IPA in your Downloads folder. Install it with AltStore Classic, SideStore
or Sideloadly.

**No Mac? (experimental)** PadMint 0.5.27 or newer builds DinoPad for iPhone or iPad
on Windows 11 (x64 or ARM64) with Visual Studio 2022 Build Tools (**Desktop
development with C++**). PadMint adds the game code it builds on your PC to the
game-free app attached to the release, and nothing of yours is uploaded. Builds pass
on Windows 11 ARM64, but a Windows-built copy has not been played on a device yet.
See the [portable module](docs/PORTABLE_MODULE.md).

**On Linux (experimental).** PadMint 0.5.34 or newer builds DinoPad for iPhone or iPad on Linux (x64 or ARM64) the same way, from your own Dinosaur Planet (December 2000 prototype) ROM. Install a C++ compiler first (`sudo apt install build-essential`, or `sudo dnf install gcc-c++`); PadMint checks for it, and for the libxml2 library its linker needs, before downloading anything. On 8 November PadMint 0.5.34 built it from the v0.3.1 release on Debian 12 ARM64 (317 s) and x86-64 (117 s, under Rosetta), in clean containers on a Mac; a Linux-built copy has not yet been played on a device. Installing the IPA still needs a Windows PC or Mac, because Sideloadly has no Linux version.

**After installing:** put your dump in Files or iCloud Drive, open DinoPad and select
it. DinoPad verifies and privately imports the file and rejects a renamed, modified
or wrong-revision image. From DinoPad Home, choose **Start Dinosaur Planet**,
acknowledge the archival warning, and play.

The IPA contains code translated from your dump. It is yours alone, so never share it.

**Updating:** install the new copy over the old one with the same tool and Apple ID,
and your ROM, saves, settings and touch layouts stay. Deleting the app deletes its
local data, so back up anything important first.

### Restored Adventure: private self-build

The base edition cannot be converted to Restored Adventure by importing an `.nrm`
file. DinoPad's iOS/iPadOS port uses ahead-of-time native code and does not permit
JIT or runtime executable mod loading, so DinoMod Enhanced must be compiled into a
separate app and signed by the person building it. If you obtain DinoMod Enhanced
**v0.9.3** from its [official project](https://github.com/EoinODoodles/dinomod-enhanced-recompiled),
follow the [private Restored build steps](docs/BUILDING.md#restored-adventure-private-self-build).
The result is for your private use only and must not be redistributed without
DinoMod permission.

## Current status

DinoPad 0.3.3 is the current release. It makes the game come up the right way up and
fill the screen when iPadOS shows DinoPad on a TV or monitor, and every build now
answers PadMint's link so PadMint can open it. It was tested on an iPad Pro connected
to a 1280×720 TV with a controller: installed over the previous build with saves
kept, opened from PadMint and played.

| Target | Verified development state |
|---|---|
| macOS arm64 | Native app, RT64 Metal rendering, audio, native launcher and ROM import, isolated modes and saves, controller support, keyboard and mouse defaults, windowed/fullscreen switching and clean shutdown |
| iPhone and iPad Simulator | Native launcher and importer, complete touch shell, Restored gameplay, save-preserving relaunch and bounded 600-second runs |
| Physical iPhone/iPad | Signed builds installed in place with ROMs, saves and settings preserved. Restored Adventure exercised on both form factors. Physical-iPad controller play and reconnect work |

These results include private Restored development builds beyond the public base edition.

Still open:

- A full Restored start-to-credits playthrough and chapter-boundary matrix.
- Rumble, Bluetooth audio, thermal behavior, memory pressure, interruption handling
  and the full update-preservation matrix need broader hardware coverage.
- The archival prototype is unfinished and can contain progression blockers.
- Individual touch controls are not yet exposed as separate accessibility elements.
- Restored Adventure remains development-only until DinoMod publishes compatible
  terms or grants redistribution permission.

See [the player guide](docs/PLAYER_GUIDE.md), [status](docs/STATUS.md),
[known issues](docs/KNOWN_ISSUES.md), [technical debt](docs/TECHNICAL_DEBT.md),
[UI parity](docs/UI_PARITY.md) and the [playtest matrix](docs/PLAYTEST_MATRIX.md).

## Frequently asked questions

<details>
<summary><strong>Can I download an app or IPA?</strong></summary>

No. The app contains code translated from the game, so PadMint builds your own base
edition from your dump. See [Get DinoPad](#playing-dinopad).

</details>

<details>
<summary><strong>What is static recompilation? Is this an emulator?</strong></summary>

Static recompilation translates the supported N64 program into native arm64 code
before the app is built. DinoPad runs that generated code with N64ModernRuntime and
RT64. It does not emulate an N64 and does not generate executable code at runtime.

</details>

<details>
<summary><strong>Can DinoPad run another ROM or a patched ROM?</strong></summary>

No. DinoPad supports exactly one December 2000 prototype and verifies the normalized
input before accepting it. The ROM is never bundled, uploaded, downloaded or shared
by DinoPad.

</details>

<details>
<summary><strong>How do the controls work?</strong></summary>

Xbox-style controllers use the ordinary N64 layout, with the right stick as the C
buttons and Menu as Start. iPhone and iPad have editable touch layouts that hide while
a controller is connected. **Show Touch Controls** in the three-dot menu brings them
back. On touch screens, holding Z for half a second locks targeting until the next Z
tap. On a Mac, WASD moves, left click or `Space` is A, right click or `X` is B, and
`Tab` opens DinoPad's settings. See the [full control tables](docs/PLAYER_GUIDE.md#controls).

</details>

<details>
<summary><strong>Is Restored Adventure a public DinoMod release?</strong></summary>

No. Its static integration is development evidence only. DinoPad cannot publish a
Restored build until DinoMod's rightsholders provide a compatible redistribution
grant. The separate base build excludes all DinoMod code and data and passes the
repository's compliance gate.

</details>

<details>
<summary><strong>Is DinoPad a fork of Dinosaur Planet: Recompiled?</strong></summary>

DinoPad is an Apple integration built from a pinned checkout of Dinosaur Planet:
Recompiled, with a maintained patch series and a new native product shell around it.
"Fork" is directionally correct, but incomplete. This repository stores adapters and
replayable patches instead of a silent copy of the entire upstream tree.

</details>

<details>
<summary><strong>Who made the recompilation and restoration?</strong></summary>

The [Dinosaur Planet: Recompiled](https://github.com/DinosaurPlanetRecomp/dino-recomp)
contributors made the base game recompilation project. The
[DinoMod Enhanced](https://github.com/EoinODoodles/dinomod-enhanced-recompiled)
contributors made the restoration fixes used by Restored Adventure. DinoPad credits
and depends on both and does not rebrand their work as its own.

</details>

<details>
<summary><strong>Did DinoPad bring RT64 or Metal to macOS?</strong></summary>

No. [RT64](https://github.com/rt64/rt64) already supported Metal and macOS. DinoPad
adapts that renderer and the surrounding game and runtime stack for this Apple app,
and carries the mobile, UIKit, cross-build and lifecycle patches iPhone and iPad need.

</details>

## Report a problem

On iPhone or iPad, open the **•••** menu and choose **Share Diagnostics & Logs…** to
save a diagnostic report you can review. Then
[open an issue](https://github.com/chrissotraidis/dinopad/issues) with your device,
its OS version, the DinoPad version, how you built and installed it, and the steps
that led to the problem.

Never attach a ROM, saves, generated game code, an IPA or signing material.

## Build and contribute

Development uses an Apple Silicon Mac with Xcode, CMake, Ninja, Git, Python 3 and a
MIPS-capable Clang. Once private generation is set up:

```sh
scripts/build-macos-app.sh --rom /absolute/path/to/your/rom
scripts/build-ios-simulator.sh
scripts/check-repo-safety.sh
```

Maintained upstream changes live as reviewable patches under [`patches/`](patches/).
Never add a ROM, save, generated game code, private fixture, signing material or local
absolute path to the repository.

[Build instructions](docs/BUILDING.md) · [Architecture and repository guide](docs/ARCHITECTURE.md) ·
[Upstream sources and patches](docs/UPSTREAM.md) · [Testing](docs/TESTING.md) ·
[Release checklist](docs/RELEASE_CHECKLIST.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for DinoPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup, building with PadMint and installing, share how it runs
on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/dinopad/issues)
with your device, its OS version and the steps that led to it.

## License

> [!CAUTION]
> **DinoPad-owned work is GPL-3.0-only, but that grant does not relicense game
> material or third-party projects.** Each upstream retains its own terms.
> DinoMod publishes no redistribution license, so only the build that excludes
> all DinoMod code and data currently passes the public-package compliance gate.

See [LICENSE](LICENSE), [rights and licensing](docs/RIGHTS_AND_LICENSES.md), the
[DinoMod integration and permission boundary](docs/DINOMOD_INTEGRATION.md) and the
[package-rights inventory](docs/PACKAGE_RIGHTS_INVENTORY.json) before sharing source
or a build.

## Legal

DinoPad is independent and unofficial. It is not affiliated with or endorsed by
Nintendo, Rare, Microsoft, Dinosaur Planet Recompiled, DinoMod Enhanced, PaperPad,
or any of their contributors. Game names, assets, characters, copyrights, and
trademarks belong to their respective owners.

The tracked repository contains no ROM, save, extracted game asset, generated
playable game source, private fixture, signing identity, or redistributable Restored
package. A ROM-free executable may still contain locally generated code derived from
user-supplied game data. That disclosed copyright-risk question is tracked as an
advisory. The release gate passes for the audited base build and fails closed for
Restored Adventure while DinoMod permission is absent. This project does not provide
or link to game-data downloads.
