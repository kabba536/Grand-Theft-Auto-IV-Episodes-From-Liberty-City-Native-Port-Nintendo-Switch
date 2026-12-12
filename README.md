# Grand Theft Auto IV: Episodes From Liberty City Native Port for Nintendo Switch

GTA4NX EFLC is a native port of *Grand Theft Auto IV: Episodes from Liberty City* (*The Lost and Damned* and *The Ballad of Gay Tony*) for Nintendo Switch, based on the static recompilation of the original Xbox 360 executable.

Experience both Liberty City expansions directly on Nintendo Switch hardware, with an optimized native rendering pipeline, dedicated runtime fixes, custom settings and continued development.

No game files are included. You must provide your own legitimate copy of *Grand Theft Auto IV: Episodes from Liberty City*.

> [!IMPORTANT]
> **GTA4NX EFLC is currently in active development.**
>
> Both *The Lost and Damned* (TLAD) and *The Ballad of Gay Tony* (TBOGT) are running natively on Nintendo Switch hardware, with ongoing work focused on reaching performance parity with GTA4NX v158 and resolving expansion-specific visual and CPU bottlenecks.
>
> Always use the dedicated EFLC runtime package and do not mix files with the base GTA IV release.

https://github.com/user-attachments/assets/6c379843-872e-445e-98f2-81b831a958dd

## Download

### GTA4NX EFLC — Current Development Build

**[View Releases](https://github.com/kabba536/Grand-Theft-Auto-IV-Native-Port-Nintendo-Switch/releases)**

The EFLC runtime runs as an independent build alongside the base GTA4NX port, carrying over the rendering pipeline, custom menu, memory management and platform optimizations developed for GTA4NX v158, along with EFLC-specific recompilation hooks and fixes.

Always download the complete runtime package from the release page.

**Do not mix executables, configuration files or shader caches between different versions or between base GTA IV and EFLC.**

---

## Performance

Performance results will be updated as testing progresses on actual Nintendo Switch hardware across both *The Lost and Damned* and *The Ballad of Gay Tony*.

Performance varies depending on internal resolution, console model, clock speeds, expansion, location, time of day, traffic, weather and graphical effects.

### Target & Current Status

| Configuration | Status |
|:---|:---|
| Target baseline | Performance parity with **GTA4NX v158** |
| Current focus | Per-draw CPU cost, frame pacing and expansion-specific shader/state handling |
| Supported resolutions | **960 × 540** (recommended for performance) / **1280 × 720** |

A consistent, smooth experience across both expansions in Liberty City remains one of the project's main development objectives.

### Overclocking

Overclocking is optional.

GTA4NX EFLC is designed to run at stock Nintendo Switch clock speeds. Higher clock speeds may improve performance, reduce frame-time spikes and help maintain smoother gameplay in demanding areas.

---

## Graphics and Visual Improvements

The EFLC port inherits the rendering pipeline corrections introduced in GTA4NX v158, alongside ongoing expansion-specific fixes.

### Lighting and HDR

- Corrected excessive white brightness.
- Improved HDR exposure calculations.
- Improved lighting consistency across episodes.
- Corrected shader arithmetic.
- Improved preservation of each expansion's distinct visual atmosphere.

### Shadows

- Improved vehicle and pedestrian shadows.
- Corrected shadow rendering inconsistencies.
- Improved depth-buffer handling.
- Corrected disappearing and flickering geometry.

### Reflections and Transparency

- Improved vehicle reflections.
- Corrected reflection mipmap handling.
- Improved window and glass rendering.
- Corrected transparency inconsistencies.
- Addressed flickering and stale-binding artifacts.

### Rendering Optimizations

- Improved GPU synchronization.
- Reduced redundant graphics operations.
- Improved GPU resource management.
- Optimized shader processing.
- Improved rendering-state handling and delta tracking.
- Improved depth-buffer restoration.
- Improved graphics memory management.
- Reduced unnecessary memory transfers.

---

## CPU and System Optimizations

GTA4NX EFLC includes ongoing optimization work designed specifically for Nintendo Switch hardware.

Development areas include:

- Multicore processing.
- Parallel rendering.
- CPU thread scheduling.
- Native ARM64 execution.
- Profile-guided optimization (PGO).
- Audio processing and EFLC-specific audio hooks.
- Animation and job-worker processing.
- Memory allocation.
- Resource streaming.
- Texture management.
- Shader and pipeline caching.
- Frame-time consistency.

Further improvements are actively being developed, particularly for demanding city areas, expansion-specific effects and stock-clock performance.

---

## GTA4NX Custom Menu

GTA4NX EFLC includes a custom in-game settings menu designed to allow players to configure their gameplay experience directly from the console.

### Opening the Menu

Press the following buttons simultaneously:

**L + R + D-PAD UP**

The menu includes options for:

- Internal rendering resolution.
- Graphics settings.
- Performance settings.
- Frame-rate configuration.
- Control configuration.
- Advanced rendering options.
- Additional gameplay and system settings.

### Recommended Performance Configuration

Players looking for higher and more consistent frame rates can select:

**960 × 540 (540p)**

For players who prefer higher image quality, higher internal resolutions (such as 720p) are also available, although these increase GPU workload.

Some settings require a game restart before taking effect.

---

## Stability and Playability

GTA4NX EFLC is undergoing active developer testing across both *The Lost and Damned* and *The Ballad of Gay Tony*.

- Both expansions boot and are playable on Nintendo Switch hardware.
- Exploration, driving, combat and missions are actively being tested.
- Remaining visual glitches and performance drops are being tracked and resolved in ongoing builds.

As development continues, stability and compatibility may vary across specific missions, locations and hardware configurations.

---

## How It Works

GTA4NX EFLC is not an emulator.

The original Xbox 360 PowerPC executable for *Episodes from Liberty City* is statically recompiled ahead of time into native ARM64 machine code.

This allows *The Lost and the Damned* and *The Ballad of Gay Tony* to execute directly on Nintendo Switch hardware.

The port includes a dedicated platform implementation and native rendering pipeline, together with audio processing, resource management, input handling, shader translation and hardware-specific optimizations.

The objective is to preserve the original *Episodes from Liberty City* experience while making the best possible use of the Nintendo Switch's hardware.

---

## Requirements

- Nintendo Switch running custom firmware, such as Atmosphère.
- Your own legitimate *Grand Theft Auto IV: Episodes from Liberty City* Xbox 360 disc image (USA).
- Sufficient free storage on the SD card for the extracted EFLC game files and shader cache.
- Homebrew Menu running in title mode.

Overclocking is optional.

---

## Installation

1. Download the GTA4NX EFLC runtime package from the [GitHub Releases page](https://github.com/kabba536/Grand-Theft-Auto-IV-Native-Port-Nintendo-Switch/releases).

2. Extract the package to the root of your Nintendo Switch SD card.

3. The runtime files should be installed in their dedicated directory:

   ```text
   sdmc:/switch/gta4nx_eflc/
   ```

4. The runtime package includes:

   ```text
   gta4nx_eflc.nro
   gta4.toml
   Precompiled shader cache (.bin / .idx)
   pipeline_list.bin
   ```

5. Extract your own *Episodes from Liberty City* disc image and copy the game files to the corresponding installation directory.

6. Open any installed Nintendo Switch game while holding **R** to enter the Homebrew Menu in title mode.

7. Select **GTA4NX EFLC**.

8. Allow the initial installation and resource preparation to complete.

9. Choose **The Lost and Damned** or **The Ballad of Gay Tony** and enjoy Liberty City on your Nintendo Switch.

> [!WARNING]
> **Do not launch GTA4NX EFLC through the Album application.**
>
> Applet mode does not provide sufficient memory for the game.

---

## Updating from an Older Version

Copy the updated runtime files (`gta4nx_eflc.nro` and `gta4.toml`) to your EFLC folder on the SD card, keeping your existing shader cache unless the release notes explicitly specify otherwise.

**Do not mix runtime components from base GTA IV builds with EFLC builds.**

Back up your save data, existing configuration and custom settings before updating.

---

## Known Limitations

Despite ongoing optimizations, the Nintendo Switch still has hardware limitations, and EFLC adds heavier assets and effects compared to base GTA IV:

- Extremely demanding city scenes may temporarily reduce frame rates.
- Heavy traffic, collisions, particles, neon lighting and complex effects can increase CPU and GPU processing costs.
- Stock clock speeds may result in occasional delayed texture loading.
- Initial shader and resource preparation may cause temporary stuttering.
- Performance varies depending on the selected internal resolution.
- Performance parity with GTA4NX v158 across both expansions remains an active development goal.

Further optimization and testing are ongoing.

---

## Development Roadmap

Future development for EFLC will focus on:

- Xbox 360 EFLC executable analysis and static recompilation.
- Native ARM64 compilation and SDK integration.
- Independent EFLC runtime with TLAD and TBOGT bootable on hardware.
- Performance parity with GTA4NX v158.
- Resolving remaining expansion-specific visual and binding artifacts.
- Further per-draw CPU and PGO optimization.
- Reduced frame-time spikes and improved frame pacing.
- Improved performance at stock clock speeds.
- Continued mission and stability testing across TLAD and TBOGT.
- Additional custom menu improvements.
- Gyroscope support.

---

## Reporting Problems

If you encounter an issue, please open a GitHub issue and provide:

- GTA4NX EFLC build/version.
- Episode (*The Lost and the Damned* or *The Ballad of Gay Tony*).
- Nintendo Switch model.
- Handheld or docked mode.
- Internal rendering resolution.
- CPU, GPU and memory clock speeds.
- Location in Liberty City.
- Description of the issue.
- Approximate gameplay duration before the issue occurred.
- Screenshots or video recordings, if available.
- Game logs compressed as a ZIP.

### Logs Directory

```text
sdmc:/switch/gta4nx_eflc/logs/
```

Do not upload copyrighted game files, disc images or title updates.

---

## Support the Project

GTA4NX is a free, non-commercial community project.

Countless hours have been invested in development, optimization, testing and correcting graphical issues to bring *Grand Theft Auto IV* and *Episodes from Liberty City* to Nintendo Switch.

If you appreciate the work and would like to support continued development, you can contribute through PayPal.

[**Support GTA4NX through PayPal**](https://www.paypal.com/pt/digital-wallet/send-receive-money/send-money)

**Recipient:**

```text
kabbapaypal@gmail.com
```

Contributions will be reinvested in development costs and future projects requested by the community.

Donations are entirely optional. They do not purchase access, features or guarantee release dates.

See [SUPPORT.md](SUPPORT.md) for additional information.

---

## Credits

**Kabba536** — GTA4NX & EFLC development, Nintendo Switch optimizations, graphical corrections, performance improvements, custom in-game menu and project maintenance.

This Nintendo Switch port builds upon contributions, tools and technical foundations from the following projects and developers:

- [**Liberty Recompiled**](https://github.com/OZORDI/LibertyRecomp) — Original static recompilation of Grand Theft Auto IV for Xbox 360.
- [**LibertyRecompAndroid**](https://github.com/vaduur/LibertyRecompAndroid) (vaduur) — ARM64 porting foundations.
- **ReXGlue** (Tom Clay), derived from **Xenia** (Ben Vanik and contributors) — Xbox 360 recompilation runtime.
- **TheGabr0** — Shared technical foundations.
- **reNut** — Rendering and Xbox 360 porting foundations.
- **mesa-switch** (danfromtico, NaGaa95) — Nintendo Switch graphics development foundations.
- **StevensND** — Need for Speed: Most Wanted Nintendo Switch port and technical reference.
- **switchbrew / devkitPro** — Nintendo Switch homebrew libraries and development toolchain.
- **FFmpeg** — Audio decoding.
- **Community testers** — Gameplay testing, performance reports, bug reports and feedback.

Additional third-party notices and licensing information are provided in the corresponding project files.

Special thanks to everyone supporting, testing and contributing to the project.

---

## Source Code

GTA4NX is distributed under the GNU General Public License v3 (GPL-3.0), subject to applicable third-party licensing terms.

Corresponding source code and build modifications must be made available in accordance with the applicable license requirements.

Building the project requires your own legitimate game executable.

No copyrighted game files are distributed with this project.

---

## License and Disclaimer

See [LICENSE](LICENSE) for licensing information.

Grand Theft Auto IV, Episodes from Liberty City, The Lost and Damned, The Ballad of Gay Tony and all associated intellectual property belong to Rockstar Games and Take-Two Interactive.

This is an independent, non-commercial fan project.

It is not affiliated with, sponsored by or endorsed by Rockstar Games, Take-Two Interactive or Nintendo.

Users must provide their own legitimate copy of *Grand Theft Auto IV: Episodes from Liberty City*.

---

**Grand Theft Auto IV: Episodes from Liberty City on Nintendo Switch.**

**Welcome back to Liberty City.**

The project continues.
