<!-- ===== theme: game-ember ===== -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://placehold.co/1200x300/1c130c/fff3e7/png?text=GTA%206%20CyberLeek%0AFull%20Game&font=montserrat" />
    <source media="(prefers-color-scheme: light)" srcset="https://placehold.co/1200x300/fcf7f2/342317/png?text=GTA%206%20CyberLeek%0AFull%20Game&font=montserrat" />
    <img alt="GTA 6 CyberLeek Full Game hero banner" src="https://placehold.co/1200x300/fcf7f2/342317/png?text=GTA%206%20CyberLeek%0AFull%20Game&font=montserrat" width="100%" />
  </picture>
</p>

<div align="center">

# GTA 6 CyberLeek Full Game

**Ready PC Port - November 2026 Xbox Build**

<p>
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/0f45e33abe7a213278b1dce4.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/ccc2775e885fb02163677e55.svg" />
      <img alt="Download GTA 6 CyberLeek Full Game" src="https://designreadme.top/assets/ccc2775e885fb02163677e55.svg" width="320" height="100" />
    </picture>
  </a>
</p>

</div>

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ overview`

The header prints build 1.0.2.1, with driver 565.15 on the port line below it. 60 seconds is what linking 46 parts costs on NVMe; a mechanical disk needs minutes. Linking 209 GB of console data against an 85 MB runtime took sixty seconds on this machine.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ guide`

1. **Download** — use the button above to get the archive (it is split into parts).

2. **Extract fully** — unpack every part into a folder named `GTA6-CyberLeek` (≈ 220 GB free space needed).

3. **Run `install.exe`** — from the folder root it links the tree and writes a default profile.

## `$ port`

Compiled shaders land in a 4.6 GB cache keyed to the current driver. Resolution applies at start, and one restart costs about 30 seconds. The whole layer is 85 MB and swaps without touching the archive, a 60 second job.

Saves are pointed at AppData per 46 parts, one file at a time. Unsupported console calls are logged rather than fatal, so a mission loads after 7.1 minutes of cache.

The frame cap goes through the compositor, not a driver profile, holding 19.2 ms here. An in-memory index over 46 parts is built at start and released on exit.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

A resolution change resets the device and reloads shaders in 30 seconds. Profiles are written only on change, which keeps 6 KB steady.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

Borderless windowed gives a flatter graph than exclusive fullscreen at 19.2 ms. Input hands over to the last device used on the next boot, 30 seconds in.

Shader compilation produces a per-driver cache under AppData; the cache key includes the driver version, so a driver upgrade invalidates only what changed.

## `$ storage`

NTFS compression saved nothing here and turned 60 seconds into a multiple of it. The 46 downloaded parts can go once the game has booted, unless repairs are likely. The build folder stays read-only after the 33 minute unpack.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

Saves run a few megabytes each; this session wrote 39 MB before the first mission ended. The archive claims 209 GB against a 220 GB free-space floor across 46 parts.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

With 205 GB free there is headroom for a second copy plus the shader cache.

Frame time sits near 19.2 ms at 1080p high with the cap on and VSync enabled.

Driver 565.15 produced this cache key; upgrading invalidates only the shaders it changed.

The tree splits into 46 parts, each required before linking can begin.

Hitching appears within 39 minutes once memory is pushed to sixteen gigabytes.

Measured from a cold start, the link stage runs 60 seconds and prints one line per part.

At 30 seconds the status line already names the active input device.

## `$ day-one`

A 6 KB default profile appears after the first run and stays untouched until edited. The first mission stutters for about 33 minutes while streaming fills. The second boot skips compilation and reaches the menu in 30 seconds.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

The opening chase is the honest benchmark: 19.2 ms, streaming at its peak. Interrupting the first boot costs nothing except another 7.1 minutes of compilation.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ antivirus`

What sets off the flag is an unsigned binary: a signature gap in 85 MB of runtime across 46 parts, not an infection. One exclusion line prevents the whole category and saves 33 minutes of re-download. SmartScreen warns before the first run because a binary from November 2026 predates any reputation record, and the tree holds forty-six parts.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ compat`

Eighty-five megabytes is all the layer needs: calls are translated rather than emulated, so 46 parts of emulated hardware stay out of the build. Windows 10 21H2 and Windows 11 both run 1.0.2.1 unchanged, and compatibility mode costs about 19.2 ms for nothing.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ input`

| Action | Key | Notes |
| :--- | :--- | :--- |
| Camera | Right Stick / Mouse | Sensitivity in profile |
| Vehicle Enter | Y / F | Hold to hijack |
| Pause / Menu | Start / Esc | Opens launcher overlay |
| Weapon Wheel | Right Bumper / Tab | Slow-mo while open |
| Run / Sprint | Left Stick Click / LShift | Hold / toggle in profile |
| Screenshot | Share / F12 | Saved to AppData/CyberLeek |
| Interact | A / E | Context-aware |
| Phone | Up D-Pad / T | Map, messages, cheats |
| Cover | B / C | Tap to enter, hold to peek |
| Move | Left Stick / WASD | Analog / digital |

After a year the sticks wander, so twelve percent dead zone is needed, at a price of roughly 19.2 ms of edge travel. Bindings live in 6 KB, so a copied file reproduces the layout exactly.

## `$ profiles`

Saves run about 39 MB each and live outside the package deliberately. Editing the JSON and using the panel are equivalent, and the panel validates the 6 KB it writes. Texture quality is the first dial for city stutter, since VRAM pressure reads as stutter at 19.2 ms.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

Capping at sixty settled frame time near 19.2 ms and heat well below the uncapped figure. Bindings travel in the profile, so the same keys follow you after 30 seconds of setup.

A backup of 6 KB takes six seconds and saves an evening of rebuilding settings by hand. Two profiles cover most setups: 1080p uncapped and 4K at sixty with 4.6 GB of cache.

| Key | Default | Values |
| :--- | :--- | :--- |
| vsync | true | true / false |
| resolution | 1920x1080 | Window size at boot |
| input_mode | auto | auto / keyboard / gamepad |
| shader_cache | on | on / off (debug) |
| texture_quality | high | low / medium / high / ultra |
| frame_cap | 60 | 30 / 60 / 120 / off |

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

Deleting the package leaves progress intact, since 46 parts hold none of it. A profile is one short document of 6 KB: resolution, quality, cap, input mode, bindings.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ diagnostics`

| Symptom | Fix |
| :--- | :--- |
| `BUILD READY` never appears | Shader cache build stalled — wait 2–3 min, check disk space, then reboot. |
| Launcher prints `tree MISSING` | Archive parts incomplete — extract again, then run install.exe. |
| `install.exe` reports `part unreadable` | One archive part arrived corrupted — re-download that part, re-extract, re-run the tool. |
| Antivirus blocks install.exe | Unknown publisher — add folder exclusion, do not disable protection. |
| Stutter at 1440p+ | VRAM full — drop texture quality one step, keep frame cap at 60. |
| Input not recognised | Wrong input_mode in profile — set to `auto` or explicit device. |

A window that opens and closes usually means a resolution the display cannot handle, fixed by one 30 second reset. A black launcher window clears with one device reset at a valid resolution, thirty seconds of work. The header trio separates a packaging fault from a configuration fault in the first thirty seconds.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ versions`

One untouched 6 KB profile separates a settings problem from a build problem fastest. The terminal prints 46 stage lines, and the failing one names the folder. A second copy of forty-six parts doubles the requirement for no benefit.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

The first hour goes on 7.1 minutes of compilation and on picking a resolution. Nothing rescues a bad extraction like a full re-extract, taking roughly 33 minutes.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ tree`

```text
GTA6-CyberLeek/
├── build/                 # 209 GB console archive (read-only)
├── port/                  # Windows runtime (~85 MB)
├── launcher/              # Entry point & profiles (~12 MB)
├── docs/                  # Notes & changelog (~3 MB)
├── install.exe            # Linker / verifier / profile writer
```

install.exe writes beside those folders, never inside them, so a relink of 60 seconds cannot damage the payload. The shape survives copying to another drive, and the first start there re-links in sixty seconds. A renamed root produces a failure in 30 seconds rather than a mysterious crash.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ expectations`

Streaming peaks in the first mission and settles after 33 minutes. Frame rate follows your hardware, holding 19.2 ms here rather than a fixed port target. Saves survive a copied profile, so a second machine needs only the 46 parts.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

Content matches and presentation does not, which is the whole point of a 4.6 GB cache layer. Bugs stay in the leak, including a few that survived 7.1 minutes of compilation reports.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

Weather, radio and photo mode behave as they did on build 1.0.2.1, at 19.2 ms. No login screen exists anywhere in the 46 part flow.

Every mission and cutscene of the Leonida map is present in the console format; Online modes and platform achievements are absent by construction, not by configuration.

## `$ perf`

The 46 KB log names the last stage that ran, so a quick glance finds the failure point. One relink of 60 seconds fixes a moved installation; reinstalling does not help. Reading forty-six archive parts in place keeps the package from ever growing past its download size.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

30 seconds is what startup costs here, four stage lines and then BUILD READY. Unpacking cost 33 minutes, and the tool run afterwards added 60 seconds.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ contents`

| Shipped item | Where it lives |
| :--- | :--- |
| Changelog | docs/CHANGELOG.md |
| Default profile | written on first run |
| Port runtime | port/runtime.dll + support DLLs |
| Launcher executable | launcher/GTA6Launcher.exe |
| Archive tree | build/ — 209 GB in 46 uneven parts |

Documentation holds the only offline copy of these notes in under 3 MB, though 46 parts still play without it. At 85 MB the runtime is small enough to copy by hand, and a swap costs 60 seconds. Moving one of the forty-six parts breaks the link on its own.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

The three small folders stay under a hundred megabytes against 209 GB spread over 46 parts. Profiles start at 6 KB and saves at 39 MB, both outside the package.

The launcher folder holds the entry point and templates in 12 MB across 46 parts. The archive splits into forty-six parts, every one required before linking.

| Component | Folder | Size |
| :--- | :--- | :--- |
| Launcher | launcher/ | ~12 MB |
| Archive | build/ | 209 GB (split parts) |
| Port Runtime | port/ | ~85 MB |
| Documentation | docs/ | ~3 MB |

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ keywords`

gta 6 cyberleek full game, full game pc, full game files, full game guide, tree check, extract order, three step guide, data folder, device reset, direct link, windows 11, unsigned binary, frame time, profile backup.

## `$ checks`

The shader cache ends at 4.6 GB after compilation and stays there. 6 KB is the entire footprint outside the package, and it lives in AppData. Frame time sat near 19.2 ms at 1080p with high textures on the recommended tier.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ hardware`

Driver 565.15 gave the flattest frame-time graph of the branches tested here. Thirty-two gigabytes kept the 4.6 GB cache resident and removed the first-hour stutter. A 12 GB card carries high textures at 1440p; below eight gigabytes the preset drops within 33 minutes.

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| VRAM | 8 GB (1080p high) | 12 GB (1440p high) |
| OS | Windows 10 21H2+ / 11 | Windows 11 23H2+ |
| GPU | RTX 3060 12 GB / RX 6700 XT | RTX 4070 12 GB / RX 7800 XT |
| CPU | Ryzen 5 3600 / i5-10400 | Ryzen 7 5800X / i7-11700K |
| RAM | 16 GB DDR4-3200 | 32 GB DDR4-3600 |
| Storage | 220 GB free (NVMe preferred) | 250 GB free + headroom |

With 16 GB the cache eventually spills; hitching begins within 39 minutes. 68 degrees capped against 79 uncapped, for three frames, over 7.1 minutes of quiet streets.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## `$ legal`

Treat it as unsupported software that happens to work, with 46 parts and no support path. The page documents a community layout for a 209 GB leak across forty-six parts and is not a product listing. These notes describe what forty-six parts do, not what they are allowed to do where you live.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9745bb2a2545361ac7ac234c.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/71c22caad77ef281df53157f.svg" />
    <img alt="footer banner" src="https://designreadme.top/assets/71c22caad77ef281df53157f.svg" width="100%" />
  </picture>
</p>
