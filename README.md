# SNES/NES Receiver

[![Tests](../../actions/workflows/test.yaml/badge.svg)](../../actions/workflows/test.yaml) [![Layout](../../actions/workflows/gds.yaml/badge.svg)](../../actions/workflows/gds.yaml) [![Datasheet](../../actions/workflows/docs.yaml/badge.svg)](../../actions/workflows/docs.yaml)

**Plug a 1980s or 1990s game controller into a RISC-V processor.** This peripheral does the talking to the controller by itself, so software reads the buttons with a single byte load.

It was SHaRC's entry in Tiny Tapeout's [RISC-V peripheral competition](https://tinytapeout.com/competitions/risc-v-peripheral/) and is built into the shared [TinyQV "Berzerk" chip](https://tinytapeout.com/chips/ttsky25a/tt_um_tt_tinyQVb), next to peripherals from designers around the world.

<p align="center"><a href="#layout"><img src="docs/layout/all_layers.png" width="520" alt="The chip layout: coloured metal layers over rows of logic cells"></a></p>

**[Chip page](https://tinytapeout.com/chips/ttsky25a/tt_um_tt_tinyQVb)** · **[Datasheet](docs/info.md)** · **[Bring-up plan](docs/bringup.md)** · **[Manufactured version](../../releases/tag/ttsky25a-tapeout)** · **FPGA videos: [NES](https://drive.google.com/file/d/1BqGLOE_gKf2GouaVBYqFd00kkwdsnnQ2/view?usp=sharing), [SNES](https://drive.google.com/file/d/1PY9-svxJRjp5iImp9vOvUZB5ECgRoXVd/view?usp=sharing)** · **[SHaRC website](https://sheffield-chip-design-team.github.io/SHaRC/projects.html)**

## At a glance

| | |
|---|---|
| Made on | Tiny Tapeout SKY 25a, inside project 687, SkyWater 130 nm |
| Status | Manufactured. Both controllers shown working on an FPGA. Silicon result: [not yet recorded](docs/bringup.md#results) |
| Processor | [TinyQV](https://github.com/MichaelBell/tinyQV), a small RISC-V core, at 64 MHz |
| Controllers | NES (8 buttons) by wire, or SNES (12 buttons) through a [Gamepad Pmod](https://github.com/psychogenic/gamepad-pmod) |
| Interface | Three read-only byte registers |

## Read a controller in C

```c
#include <gpio.h>                                  // from tinyQV-sdk

volatile uint8_t* pad = (volatile uint8_t*)PERI_BASE_ADDRESS(18);

enable_all_outputs();                              // NES only: hand over
set_gpio_func(6, 18);                              // the latch pin
set_gpio_func(7, 18);                              // and the clock pin

if (pad[0] & 0x80) jump();                         // A
if (pad[0] & 0x01) walk_right();                   // Right
if (pad[2] & 0x01 && pad[1] & 0x08) special();     // X, on a SNES pad
```

| Offset | Register | Bit 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | Standard buttons | A | B | Select | Start | Up | Down | Left | Right |
| 1 | SNES extra buttons | 0 | 0 | 0 | 0 | X | Y | L | R |
| 2 | Status | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SNES connected |

A pressed button reads 1. The chip holds two copies: index **18** at `0x8000420` with synchronised inputs (use this one), and index 31 at `0x80004F0` without.

## How it works

```mermaid
flowchart LR
  NES[NES pad] -- data --> N[NES receiver] -- latch, clock --> NES
  SNES[SNES pad] --> PMOD[Gamepad Pmod] -- latch, clock, data --> D[SNES decoder]
  N --> SEL{SNES present?}
  D --> SEL --> REG[Three registers] --> CPU[TinyQV RISC-V]
```

The two paths work in opposite directions. For **NES**, the peripheral is in charge: it sends a 24 µs latch pulse and then clock pulses, and shifts in eight buttons, once every 204 µs. For **SNES**, the Gamepad Pmod polls the pad and streams 12 bits to the peripheral, which only listens. If a SNES pad answers, its buttons are used; if not, the NES buttons are.

## Pins

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| `ui[1]` | NES data | `uo[6]` | NES latch |
| `ui[2]` | SNES data | `uo[7]` | NES clock |
| `ui[3]` | SNES clock | | |
| `ui[4]` | SNES latch | | |

Controllers must run from 3.3 V: the inputs are not 5 V tolerant.

## Known limits

- **The Gamepad Pmod needs jumper wires.** Its own pin order (latch 4, clock 5, data 6) differs from this peripheral's (latch 4, clock 3, data 2).
- **NES needs setting up in software.** `uo[6]` and `uo[7]` carry the processor's debug signals until a program hands them over.
- **At most two SNES buttons at a time.** Three or more held together are treated as a bad reading, and all buttons read 0.

## What is in this repository

- [`src/snes_nes_rec_peripheral.v`](src/snes_nes_rec_peripheral.v) and [`src/Receiver_Core.v`](src/Receiver_Core.v): the peripheral
- `src/test_harness/`: an SPI test harness, so that the peripheral can be built and tested without the processor
- `test/`: the [cocotb](https://www.cocotb.org/) tests, with a model of an NES pad
- [`docs/`](docs): datasheet, bring-up plan, layout images

## Layout

The layout last published by this repository's GDS workflow (commit `2824a37`), which is the peripheral in its test harness, 161.00 × 111.52 µm (1x1 tile) in SKY130:

<p align="center"><img src="docs/layout/all_layers.png" width="640" alt="Full layout, all metal layers"></p>

Cells grey, Metal0 (local interconnect) teal, Metal1 light grey, Metal2 orange, Metal3 red, Metal4 purple, vias white.

| Cells and Metal0 | Metal1 | Metal2 |
|---|---|---|
| <img src="docs/layout/layer_cells_M0.png" width="260" alt="Cells and Metal0"> | <img src="docs/layout/layer_M1.png" width="260" alt="Metal1"> | <img src="docs/layout/layer_M2.png" width="260" alt="Metal2"> |
| **Metal3** | **Metal4** | **Vias** |
| <img src="docs/layout/layer_M3.png" width="260" alt="Metal3"> | <img src="docs/layout/layer_M4.png" width="260" alt="Metal4"> | <img src="docs/layout/vias.png" width="260" alt="Vias"> |

Metal4 is the top metal in this layout. Metal0 is the local interconnect layer. The vias image shows Via1 to Via3 together, each drawn up
to 0.11 µm wider per side, because a via is too small to see at this scale.

### Power network

VPWR red, VGND blue. The Metal4 straps run vertically and feed the Metal1 rails of the cell rows through via stacks.

<p align="center"><img src="docs/layout/power.png" width="640" alt="Power network"></p>

The images are made with [`docs/layout/render_layout.py`](docs/layout/render_layout.py) (KLayout), with the SHaRC logo added in the corner afterwards.

## Run the tests

You need Python 3 and Icarus Verilog 12 or earlier. `requirements.txt` pins the cocotb version the tests were written for.

```sh
pip install -r test/requirements.txt
cd test
make -B
```

The tests press random buttons on a model NES pad and check the registers. The SNES path was checked on an FPGA and in the simulations behind the [bring-up plan](docs/bringup.md).

## Credits

[Kwashie Andoh](https://github.com/Kwash67) and [James Ashie Kotey](https://github.com/Enjimneering), SHaRC. TinyQV is by Michael Bell. Built from Tiny Tapeout's [TinyQV byte peripheral template](https://github.com/TinyTapeout/tinyqv-byte-peripheral-template).

## Use it

Licensed under [Apache-2.0](LICENSE): free to use, change and build on, commercially too. Keep the licence and copyright notices, **credit SHaRC, and tell us what you made** on [LinkedIn](https://www.linkedin.com/company/sharc-sheffield/) or [Instagram](https://www.instagram.com/sharc_sheffield/). We would love to see it.

---

Part of **[SHaRC](https://sheffield-chip-design-team.github.io/SHaRC/)** (Sheffield Hardware and Reconfigurable Computing), the University of Sheffield's student-led chip design group. Made with [Tiny Tapeout](https://tinytapeout.com). · [Website](https://sheffield-chip-design-team.github.io/SHaRC/) · [LinkedIn](https://www.linkedin.com/company/sharc-sheffield/) · [Instagram](https://www.instagram.com/sharc_sheffield/)
