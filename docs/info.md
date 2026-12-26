# SNES/NES Receiver

Authors: [Kwashie Andoh](https://github.com/Kwash67), [James Ashie Kotey](https://github.com/Enjimneering)

Peripheral index: 18 (synchronised inputs, use this one) and 31. Both are byte peripherals on the TinyQV "Berzerk" chip (TTSKY25a), at `0x8000420` and `0x80004F0`.

## What it does

This peripheral reads a SNES or NES controller and gives software the state of its buttons in three registers.

- **NES (8 buttons):** the peripheral drives the controller itself. It sends a 24 µs latch pulse and then clock pulses, and reads all eight buttons once every 204 µs.
- **SNES (12 buttons):** a [Gamepad Pmod](https://github.com/psychogenic/gamepad-pmod) polls the controller and streams the buttons to the peripheral.
- One controller is used at a time. A SNES controller is used when it is connected, the NES controller otherwise.

The timing is for a 64 MHz clock. The design background is in the [original specification](https://docs.google.com/document/d/1l_B4vgzqy5NGJJAfXMa3Ju-xB-0VwFmkBfVjibhVOlY/edit?usp=sharing); where it differs from this page, this page matches the hardware.

## Register map

All registers are read-only. Read them one byte at a time. A pressed button reads 1.

| Address | Name | Bit 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|
| 0x00 | Standard buttons | A | B | Select | Start | Up | Down | Left | Right |
| 0x01 | SNES extra buttons | 0 | 0 | 0 | 0 | X | Y | L | R |
| 0x02 | Status | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SNES connected |

The SNES extra buttons read 0 while an NES controller is in use. When three or more SNES buttons are held together, the reading is treated as invalid and every button reads 0.

## How to test

```c
#include <stdint.h>
#include <gpio.h>
#include <uart.h>

int main(void) {
    volatile uint8_t* pad = (volatile uint8_t*)PERI_BASE_ADDRESS(18);
    enable_all_outputs();       // NES only: take uo[7:6] from the debug signals
    set_gpio_func(6, 18);       // NES latch
    set_gpio_func(7, 18);       // NES clock
    while (1)
        uart_printf("%02x %02x %02x\n", (int)pad[0], (int)pad[1], (int)pad[2]);
}
```

Without a controller, connect `ui[1]` to 3.3 V and expect `00 00 00`; connect it to ground and expect `ff 00 00`, because an NES controller pulls the line low for a pressed button. With a controller, A gives `80` in the first column and Right gives `01`. The third column is `01` while a SNES controller is connected.

The full bring-up plan is in the [project repository](https://github.com/Sheffield-Chip-Design-Team/retro-pad-rv-peripheral/blob/main/docs/bringup.md).

## External hardware

Power controllers from 3.3 V: the inputs are not 5 V tolerant.

- **NES controller** with a breakout for its plug: data to `ui[1]`, latch from `uo[6]`, clock from `uo[7]`.
- **SNES controller** with a [Gamepad Pmod](https://github.com/psychogenic/gamepad-pmod), connected with jumper wires because its pin order differs: data to `ui[2]`, clock to `ui[3]`, latch to `ui[4]`.

Both controllers were demonstrated on an FPGA: [NES video](https://drive.google.com/file/d/1BqGLOE_gKf2GouaVBYqFd00kkwdsnnQ2/view?usp=sharing), [SNES video](https://drive.google.com/file/d/1PY9-svxJRjp5iImp9vOvUZB5ECgRoXVd/view?usp=sharing).
