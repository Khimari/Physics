# Physics

Hardware-accelerated **NVIDIA PhysX 2.x** effects (debris, smoke, fluids, cloth) on AMD and Intel graphics cards. NVIDIA graphics cards are not supported: see [Supported graphics cards](#supported-graphics-cards).

One file, identical for every game. Nothing is replaced: no game, NVIDIA or Windows file is changed. No installer, no launcher, no network access.

## Download

Current version: **1.0.1**, available under **Releases** with its changes and SHA-256 checksums. Earlier versions remain available there.

| File | For |
|---|---|
| `32-bit.zip` | 32-bit games (nearly all PhysX 2.x titles); contains `winmm.dll` |
| `64-bit.zip` | 64-bit games; contains `winmm.dll` |

## Installation

1. Install NVIDIA's **PhysX System Software**. Games released before 2009 may also require **PhysX System Software Legacy**. A message names any missing package.
2. Extract `winmm.dll` from the ZIP into the folder of the game's main executable (not its launcher). To update, overwrite the existing file.
3. Enable PhysX in the game's settings.

There is nothing to configure. The GPU programs are converted in memory at every launch, so on some launches the first effects may appear with a delay.

If the folder already contains a `winmm.dll` of another mod, the two cannot be used together.

## Removal

Delete `winmm.dll`, `VkBridge.exe` and, if present, `crash.log` from the game folder. The game is then exactly as before.

## Antivirus warning

**Microsoft Defender may block or quarantine these files** as `Trojan:Win32/Wacatac.B!ml`, and games then run without Physics. `!ml` marks a machine-learning verdict; the author considers it a false positive. Microsoft does not flag the current files on VirusTotal, but flagged earlier ones.

The probable cause is how Physics works: a file named like a Windows library takes over the game's PhysX calls and starts `VkBridge.exe`, which does the computation because many 32-bit games can use only 2 GB of memory. Raising that to 4 GB (Large Address Aware) means changing the game's `.exe`, which copy protection and DRM prevent, above all on Steam; it would work only for GOG versions. Physics therefore needs `VkBridge.exe`, and the warning cannot be fixed.

VirusTotal reports of the current files (1 January 2027; results may change):

| File | SHA-256 | Flagged by | Report |
|---|---|---|---|
| `winmm.dll` in `32-bit.zip` | `ABC06C6185E378106DB585AB6D801583AA96E8272137CABCD571685F8CF94DF0` | none | [VirusTotal](https://www.virustotal.com/gui/file/abc06c6185e378106db585ab6d801583aa96e8272137cabcd571685f8cf94df0) |
| `winmm.dll` in `64-bit.zip` | `E504CD501AEBC3AA42E3230B39699C9F742696281B87701DA34ECB34843E7AA3` | DeepInstinct | [VirusTotal](https://www.virustotal.com/gui/file/e504cd501aebc3aa42e3230b39699c9f742696281b87701da34ecb34843e7aa3) |

Compare the SHA-256 of your download with the table. If you do not trust the files, do not install them.

## How it works

PhysX 2.x effects are NVIDIA CUDA programs, which other graphics cards cannot execute. Physics provides the CUDA interface PhysX expects and runs those original programs through Vulkan:

1. Games load `winmm.dll`, the Windows sound and timer library, when they start, and look for it in their own folder first. The file passes every such call on to the original in the Windows folder.
2. When the game loads PhysX, the file answers PhysX's calls to the graphics card inside that game's memory. NVIDIA's runtime remains in control of the simulation.
3. `VkBridge.exe`, a separate 64-bit process, translates the CUDA programs to Vulkan in memory, executes them and exits with the game. This way a 32-bit game keeps its limited memory for itself. The translated programs, the effect data and the Vulkan driver's memory stay outside the game, which lowers the risk of it running out of memory and crashing, and the translation uses other processor cores while the game runs.

### Files

| File | Purpose |
|---|---|
| `winmm.dll` | The only file to install. Contains `VkBridge.exe`, uncompressed and unencrypted |
| `VkBridge.exe` | Written next to `winmm.dll` on the first launch |
| `crash.log` | Written next to `winmm.dll` only after an error |

`winmm.dll` carries the name of a Windows file because games load it by that name. It is written by Khimari and identified as such in its file properties.

### System impact

- Active only in the game it is installed in; writes only to that game's folder.
- Redirects PhysX, CUDA and memory-management calls within the game process. In 32-bit games limited to 2 GB of memory, it also releases unused copies of Direct3D 9 textures.
- Reads NVIDIA's PhysX files and registry entries without modifying them.
- Asks Windows which graphics cards the PC contains, to detect NVIDIA cards.
- Requires no administrator rights; installs no services, autostart entries or registry keys.
- Uses no network connection and collects no data.

## Tested games

- Batman: Arkham Asylum
- Batman: Arkham City
- Mirror's Edge
- Alice: Madness Returns
- Borderlands 2
- Borderlands: The Pre-Sequel
- The Bureau: XCOM Declassified
- Metro 2033
- Metro: Last Light
- Cryostasis
- Rise of the Triad (32-bit and 64-bit)

**Notes**

- Batman: Arkham City: cannot be optimized further. In the heaviest effect scenes, such as the museum corridor, the frame rate is limited mainly by processor code of the game and NVIDIA PhysX, which Physics does not change.
- Rise of the Triad: GPU effects must be enabled in the game's configuration files.
- Cryostasis: GPU effects require the Shader Model 4.0 renderer.
- Games that compute PhysX only on the processor run as before; they have no GPU effects to speed up.
- Other PhysX 2.x games are expected to work.
- PhysX 3 and later versions are not supported.

## Supported graphics cards

| Graphics card | Support |
|---|---|
| AMD Radeon RX 5000 series or newer | Supported; tested on a Radeon RX 7800 XT only |
| Intel Arc B-series, Arc 130V and 140V | Should work, not tested |
| Older AMD Radeon (RX 500, Vega), Intel Arc A-series and Iris Xe | Not supported: they lack functions the effects need |
| NVIDIA | Not supported, also in a PC with a second graphics card: Physics shows a message and does not start. NVIDIA's own driver provides PhysX on these cards |

## Requirements

- Windows 11, 64-bit
- A [supported graphics card](#supported-graphics-cards) with a current driver
- Legally obtained copies of the game and NVIDIA PhysX System Software

Linux is not supported or tested. You are welcome to try Physics with Wine or Proton at your own risk; if the supplied `winmm.dll` is not loaded, set `WINEDLLOVERRIDES="winmm=n,b"`.

## Known limitations

- High GPU load. A game crash or graphics driver reset is possible; back up your saves.
- Cryostasis may crash during its intro video unless it is skipped. The same occurs without Physics.
- The files are not digitally signed, and Microsoft Defender may block them: see [Antivirus warning](#antivirus-warning).
- Do not use with online games protected by anti-cheat software.

## Reporting a problem

Open an **Issue** stating the game, exact CPU and GPU models, GPU driver version and RAM capacity. Attaching `crash.log` from the game folder is required: without it the problem cannot be traced. The file is created only after an error; if it does not exist, state that in the report.

## Legal

Unofficial, free and non-commercial. Not affiliated with, endorsed or sponsored by NVIDIA, AMD, Microsoft, the Khronos Group or any game publisher. NVIDIA, PhysX and CUDA are trademarks of NVIDIA Corporation; AMD and Radeon are trademarks of Advanced Micro Devices, Inc.; Windows is a trademark of Microsoft Corporation; Vulkan is a registered trademark of the Khronos Group Inc.

The files contain no NVIDIA code or data. Programs translated on your PC remain there.

Free for personal, non-commercial use. Please link to this page instead of redistributing the files. The source code is not public. Provided "as is", without warranty of any kind, to the extent permitted by law; use at your own risk. Rights holders may open an Issue.

Third-party software and licences: [Physics_THIRD_PARTY_NOTICES.txt](Physics_THIRD_PARTY_NOTICES.txt).
