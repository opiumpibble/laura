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

## Acerca del proyecto

**LAURA** es un fork de [larp](https://github.com/larpcity/larp), la capa de compatibilidad Xbox Series → Windows Direct3D 12, con aportes de otros proyectos de la comunidad. Está hecha para tarjetas **NVIDIA GeForce GTX serie 16** (DXR tier 1.0, sin ray tracing por hardware).

LAURA **no contiene archivos, código ni assets de juegos**, ni cache de shaders o pipelines: cada PC construye el suyo en el primer arranque.

## Características

| Área | Qué hace |
|------|----------|
| Ray tracing por software | En tarjetas NVIDIA DXR 1.0: los rayos siempre fallan, y se excluyen 64 shaders que los drivers rechazan (error `0x80070057`) |
| Iluminación interior sin RT | Luz ambiental para interiores; una ventana soleada ya no inunda una habitación, menos neblina interior |
| Frame pacing | 20 fps reales en una cuadrícula exacta con ritmo uniforme |
| Distancia de detalle dinámica | La distancia de detalle de objetos sigue el FPS real para mantener 20 fps |
| FPS estable en sesiones largas | En tarjetas con menos de 10 GB, la memoria de render targets se mantiene en la tarjeta, evitando colapsos de FPS después de 15–90 min |
| Corrección de crash NVIDIA | `laura.cmd` ajusta el heap de shaders de NVIDIA a 1024 MiB (evita `0x887A0005`) |
| Corrección de crash al cargar/guardar | Cuando el juego pausa para streaming con memoria llena, se presta memoria en vez de rechazarla (evita `0x80000003` y pantallas trabadas) |

## Créditos

LAURA es un fork de [larp](https://github.com/larpcity/larp), con complementos de otros proyectos de la comunidad. Referencia a [AURA v1.1.2](https://github.com/nogueiraaaabb/aura/releases/tag/v1.1.2) de nogueiraaaabb.

LAURA no tiene afiliación con ninguno de los proyectos anteriores.

## Cómo contribuir

Consulta [CONTRIBUTING.md](./CONTRIBUTING.md) para las reglas de pull requests, estilo de código y cómo enviar cambios.

## Licencia

[GPL-3.0-or-later](./LICENSE).
