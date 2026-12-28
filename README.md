# LAURA

> **(NOTE: THIS BUILD WAS TESTED AND MADE FOR MY PC: GTX 1660 6GB, 16 GB RAM, WIN10, DRIVER 621.57, XEON E5-2640 V3)**
> **(ANY READY-MADE SETTINGS IN SETTINGS.INI WERE MADE ENTIRELY FOR MY CONFIGURATION)**

> **Cards:** NVIDIA GTX 16 / RTX: [LAURA v1.1.2](https://github.com/nogueiraaaabb/aura/releases/tag/v1.1.2) · AMD RX 6000+: [LAURA AMD v1.1.2](https://github.com/nogueiraaaabb/aura/releases/tag/v1.1.2-amd)
>
> **Not supported:** RX 580 / RX 570, GTX 10xx, CPUs without AVX2.
>
> The v1.1.x engine is in the [`laura-engine`](https://github.com/nogueiraaaabb/aura/tree/aura-engine) branch.

**LAURA** is a fork of [larp](https://github.com/larpcity/larp), the Xbox Series to Windows Direct3D 12 compatibility layer, with additions from other community projects (see Credits). It is made for **NVIDIA GeForce GTX 16 series** cards (DXR tier 1.0, no hardware ray tracing).

> LAURA contains **no game files, code or assets**, and **no shader or pipeline cache**: each PC builds its own on the first start.

---

## English

### What LAURA changes

| Area | What it does |
|---|---|
| Software ray tracing | Runs on DXR 1.0 NVIDIA cards: ray walks always miss, and the 64 shaders those drivers refuse (error `0x80070057`) are left out |
| Interior lighting without RT | Ambient light for interiors; a sunlit window no longer floods a room, less indoor haze |
| Frame pacing | 20 real fps on an exact grid with even pacing (a late frame never shortens the next). Frame generation is included but off for now (stability first) |
| Dynamic detail distance | Object detail distance follows the real frame rate to hold 20 fps |
| Stable FPS over long sessions | On cards under 10 GB, the memory holding the game's render targets is kept on the card, so FPS no longer collapses after 15–90 minutes |
| NVIDIA crash fix | `laura.cmd` checks the NVIDIA shader heap and sets it to 1024 MiB (asks for administrator once; prevents `0x887A0005`) |
| Load/save crash fix | While the game holds play for streaming (load, save, cutscene) with its streaming memory full, memory is lent instead of refused (no `0x80000003` crash, no stuck screen after Save game) |

### Install
1. Download the zip for your card from [Releases](https://github.com/nogueiraaaabb/aura/releases) and extract all of it to a folder of yours.
2. Open **`Laura Launcher.exe`** in the main folder (requires .NET Framework 4.8).
3. On the files page, pick your game's **`game_scarlett_master.exe`** and apply.
4. NVIDIA cards with 6 to 10 GB: in *Settings → LAURA tools*, click the NVIDIA fix once (or run `fix-nvidia-crash-1024-ADMIN.cmd` as administrator).
5. Start the game from the home page. The first start compiles pipelines for your card (slow, once).
6. Coming from another version: keep your `saves` and `settings.ini` (in `data\7952987A`), delete the old folder, extract the new one and paste both back.

Without the launcher: `bin\configure.cmd`, then `laura.cmd`.

---

LAURA is not affiliated with any of the projects above.

## License
[GPL-3.0-or-later](LICENSE).
