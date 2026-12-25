![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# SNES/NES Receiver

A game-pad peripheral for the [TinyQV](https://github.com/MichaelBell/tinyQV) RISC-V CPU. It reads the button states of a SNES or NES controller and makes them available to software as memory-mapped registers.

It was SHaRC's entry in Tiny Tapeout's [RISC-V peripheral competition](https://tinytapeout.com/competitions/risc-v-peripheral/) and is built into the shared [TinyQV "Berzerk" chip](https://tinytapeout.com/chips/ttsky25a/tt_um_tt_tinyQVb) on Tiny Tapeout SKY 25a.

Authors: [Kwashie Andoh](https://github.com/Kwash67) and [James Ashie Kotey](https://github.com/Enjimneering).

## What it does

- Supports NES (8 buttons) and SNES (12 buttons) controllers, one at a time
- Detects which controller is connected, and falls back to NES if no SNES controller is present
- Presents debounced button states through three read-only registers

| Address | Register | Contents |
|---|---|---|
| `0x00` | Controller status | Bit 0: 1 when a SNES controller is active, 0 for NES |
| `0x01` | Standard buttons | The 8 buttons found on both controllers |
| `0x02` | SNES extended | The SNES-only buttons (reads 0 with a NES controller) |

The full register map, wiring and test instructions are in [docs/info.md](docs/info.md).

## What is in this repository

- `src/snes_nes_rec_peripheral.v` and `src/Receiver_Core.v`: the peripheral
- `src/test_harness/`: the SPI test harness that lets the peripheral be built and tested on its own
- `test/`: the [cocotb](https://www.cocotb.org/) tests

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

The images are made with [`docs/layout/render_layout.py`](docs/layout/render_layout.py) (KLayout).

## Built with the TinyQV peripheral template

This repository started from Tiny Tapeout's [TinyQV byte peripheral template](https://github.com/TinyTapeout/tinyqv-byte-peripheral-template), which holds the instructions for writing and submitting a peripheral. [Tiny Tapeout](https://tinytapeout.com) is an educational project that makes it easier and cheaper to get designs manufactured on a real chip.

---

Part of **[SHaRC](https://sheffield-chip-design-team.github.io/SHaRC/)**, the University of Sheffield's student-led chip design group.
