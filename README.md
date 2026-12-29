# LAURA

LAURA is an **experimental** compatibility layer that runs an Xbox Series console title
natively on Windows through Direct3D 12. It translates the title's console shaders
(DXBC/DXIL) into host GPU code, replaces the title's ray-tracing and memory-management
paths with host implementations, and manages the card's memory as one budget. LAURA is a
fork of [AURA](https://github.com/nogueiraaaabb/aura) by nogueiraaaabb, which continues
the `larp` lineage of Xbox Series-to-Windows compatibility layers.

LAURA is made primarily for **NVIDIA GeForce GTX 16 series** cards (DXR tier 1.0, no
hardware ray tracing); the engine underneath also runs on newer NVIDIA (RTX) cards, and
a separate AMD build targets Radeon RX 6000 and newer.

**LAURA contains no game files, code or assets.** You must supply your own, lawfully
obtained copy of the game. Nothing here is affiliated with, endorsed by, or an official
product of the game's developer, publisher, Microsoft, NVIDIA or AMD.

## Status and limitations

- **Experimental.** This is not a finished product: upstream release notes commonly mark
  fixes as not yet tested across many cards and systems. Expect bugs.
- **Source repository.** This fork publishes source only; it has no binary releases.
  Prebuilt AURA packages (NVIDIA and AMD) are published on the
  [upstream AURA releases page](https://github.com/nogueiraaaabb/aura/releases).
- **Not supported:** GTX 10 series and older, RX 580 / RX 570 / RX 5000 / Vega, and
  CPUs without AVX2.
- **Software ray tracing on DXR 1.0.** On GTX 16 series cards the host ray-tracing path
  runs without hardware acceleration (ray queries always miss), which changes indirect
  lighting and reflections compared to RTX cards.
- **Tested configuration:** NVIDIA GTX 1660 SUPER 6 GB, Ryzen 5 5600G, 16 GB RAM,
  Windows 10. Other configurations work but are less tested.

## What it does

| Area | What it does |
|------|--------------|
| Shader translation | Translates the title's console shaders (DXBC/DXIL) to host D3D12 pipeline state; each PC builds its own shader and pipeline cache on first start |
| Software ray tracing | Runs the host ray-tracing path on DXR 1.0 NVIDIA cards: ray queries always miss, and the 64 shaders those drivers refuse (error `0x80070057`) are left out |
| Interior lighting without RT | Ambient light for interiors; a sunlit window no longer floods a room, less indoor haze |
| Frame pacing | A fixed real-frame-rate grid with even pacing (e.g. 20 fps) via dynamic level-of-detail distance |
| VRAM budgeting | On cards under 10 GB, streamed-memory budgets and render-target residency are kept on the card so frame rate does not collapse in long sessions |
| NVIDIA crash fix | The launcher checks the NVIDIA shader heap and raises it to 1024 MiB (prevents `0x887A0005` device removal) |
| Load/save streaming fix | While the game holds play for streaming with full memory, memory is lent instead of refused (no `0x80000003` crash, no stuck screen after Save game) |

## Installation

Two supported ways to run LAURA:

1. **Prebuilt package (easiest).** Download an AURA package from the
   [upstream releases page](https://github.com/nogueiraaaabb/aura/releases)
   (NVIDIA build for GTX 16 / RTX cards; the separate AMD build is for RX 6000+; the
   NVIDIA build refuses AMD adapters at start). Extract it, run `configure.cmd` once
   pointing at your own game folder, then start the game with `aura.cmd`. See
   [`distro/AURA/README.txt`](distro/AURA/README.txt) for the package's own instructions.
2. **Build from source.** Requirements: Windows 10/11 x64, Rust (stable), Visual Studio
   2022 C++ Build Tools, Windows SDK (`dxc.exe`), and the
   [Visual C++ redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe):

   ```powershell
   cargo build --release -p larp
   ```

   The runtime files that are not in this repository (DLSS, FSR, D3D12 Agility SDK
   runtime) come with the prebuilt package; copy the built binary into a package's
   `bin\` folder to run it with all of them. The package scripts live in
   [`distro/AURA/`](distro/AURA/).

The first start compiles pipelines and shaders for your card and can take a while; do
not close the game until the compilation counter reaches 100%.

## Documentation

- [`distro/AURA/README.txt`](distro/AURA/README.txt) — package instructions (English and Portuguese)
- [`docs/`](docs/) — troubleshooting, exit codes, FAQ, environment variables, controls.
  Most of these guides were inherited from the upstream LarpCity project and describe
  its package layout (`Larp\`, `series-s.cmd`); each carries a notice. The technical
  descriptions of the compatibility layer apply to LAURA as well.
- [`docs/README-larpcity.md`](docs/README-larpcity.md) — upstream project documentation,
  preserved for attribution.

## Lineage and credits

LAURA is a fork of [AURA](https://github.com/nogueiraaaabb/aura) (nogueiraaaabb and
contributors). AURA continues the `larp` lineage: CNF's original `larp` →
[VIctory](https://github.com/Marvisak/VIctory) (Marvisak) →
[LarpCity](https://github.com/larpcity/larp) → AURA → LAURA, with additions from other
community projects along the way. Full credits, contributors and license notices are
preserved in [`docs/README-larpcity.md`](docs/README-larpcity.md). LAURA is not
affiliated with any of the projects above.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for pull request rules and commit conventions.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
