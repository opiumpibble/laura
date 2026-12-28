# LAURA

![License](https://img.shields.io/github/license/opiumpibble/laura)
![Language](https://img.shields.io/github/languages/top/opiumpibble/laura)
![Last Commit](https://img.shields.io/github/last-commit/opiumpibble/laura)

> **(NOTE: THIS BUILD WAS TESTED AND MADE FOR MY PC: GTX 1660 6GB, 16 GB RAM, WIN10, DRIVER 621.57, XEON E5-2640 V3)**
> **(ANY READY-MADE SETTINGS IN SETTINGS.INI WERE MADE ENTIRELY FOR MY CONFIGURATION)**

> **Cards:** NVIDIA GTX 16 / RTX: [LAURA v1.1.2](https://github.com/nogueiraaaabb/aura/releases/tag/v1.1.2) · AMD RX 6000+: [LAURA AMD v1.1.2](https://github.com/nogueiraaaabb/aura/releases/tag/v1.1.2-amd)
>
> **Not supported:** RX 580 / RX 570, GTX 10xx, CPUs without AVX2.
>
> The v1.1.x engine is in the [`laura-engine`](https://github.com/nogueiraaaabb/aura/tree/aura-engine) branch.

## About the project

**LAURA** is a fork of [larp](https://github.com/larpcity/larp), the Xbox Series to Windows Direct3D 12 compatibility layer, with additions from other community projects. It is made for **NVIDIA GeForce GTX 16 series** cards (DXR tier 1.0, no hardware ray tracing).

LAURA contains **no game files, code or assets**, and no shader or pipeline cache: each PC builds its own on the first start.

## Features

| Area | What it does |
|------|--------------|
| Software ray tracing | Runs on DXR 1.0 NVIDIA cards: ray walks always miss, and the 64 shaders those drivers refuse (error `0x80070057`) are left out |
| Interior lighting without RT | Ambient light for interiors; a sunlit window no longer floods a room, less indoor haze |
| Frame pacing | 20 real fps on an exact grid with even pacing |
| Dynamic detail distance | Object detail distance follows the real frame rate to hold 20 fps |
| Stable FPS over long sessions | On cards under 10 GB, the memory holding the game's render targets is kept on the card, so FPS no longer collapses after 15–90 minutes |
| NVIDIA crash fix | `laura.cmd` checks the NVIDIA shader heap and sets it to 1024 MiB (prevents `0x887A0005`) |
| Load/save crash fix | While the game holds play for streaming with full memory, memory is lent instead of refused (no `0x80000003` crash, no stuck screen after Save game) |

## Credits

LAURA is a fork of [larp](https://github.com/larpcity/larp), with additions from other community projects. Reference to [AURA v1.1.2](https://github.com/nogueiraaaabb/aura/releases/tag/v1.1.2) by nogueiraaaabb.

LAURA is not affiliated with any of the projects above.

## How to contribute

See [CONTRIBUTING.md](./CONTRIBUTING.md) for pull request rules, code style, and how to submit changes.

## License

[GPL-3.0-or-later](./LICENSE).
