# SNES/NES Receiver bring-up plan

The receiver is a peripheral inside the [TinyQV "Berzerk" chip](https://tinytapeout.com/chips/ttsky25a/tt_um_tt_tinyQVb) (TTSKY25a, project 687), so it is tested with a small C program running on that chip's RISC-V processor. Every step says what to do, what to expect and what a failure means. Step 3 needs only one jumper wire and no controller.

**Status:** no result from silicon has been recorded for this peripheral. The register values below come from simulating the copy of the RTL that was manufactured ([`ttsky25a-tinyQVb`](https://github.com/TinyTapeout/ttsky25a-tinyQVb) commit `35c3ce5`), and both controllers were demonstrated on an FPGA. The C program has been checked against the TinyQV SDK headers but has not been run on a chip.

## What you need

- Tiny Tapeout demo board with a TTSKY25a chip, and a USB cable
- [QSPI Pmod](https://github.com/mole99/qspi-pmod) on the bidirectional header: it holds the program
- Jumper wires
- Steps 4 and 5: an NES controller with a breakout for its plug, and a [Gamepad Pmod](https://github.com/psychogenic/gamepad-pmod) with a SNES controller. **Power both from 3.3 V, never 5 V:** the chip's inputs are not 5 V tolerant.
- The [TinyQV toolchain](https://github.com/MichaelBell/riscv-gnu-toolchain/releases/tag/13.2.0-tqv-1.0) in `/opt/tinyQV` and the [tinyQV-sdk](https://github.com/MichaelBell/tinyQV-sdk), `main` branch

## Where the peripheral is

It was built into the chip twice. The two copies share the controller pins and differ in one thing: copy 18 has synchronisers on its inputs, copy 31 does not. **Use copy 18.**

| | Copy 18 | Copy 31 |
|---|---|---|
| Index for `PERI_BASE_ADDRESS` and `set_gpio_func` | 18 | 31 |
| Base address | `0x8000420` | `0x80004F0` |
| Name in the chip's source | `kingslanding_snes` | `kingslanding_nes_25` |

| Offset | Register | Bits |
|---|---|---|
| 0 | Standard buttons | 7 to 0: A, B, Select, Start, Up, Down, Left, Right |
| 1 | SNES extra buttons | 3 to 0: X, Y, L, R |
| 2 | Status | 0: a SNES controller is connected |

Some earlier documents, including the page on the Tiny Tapeout website, list the status register first. The table above is what the hardware does. Read the registers one byte at a time.

## Wiring

| Signal | Chip pin | Connect to |
|---|---|---|
| NES data | `ui[1]` | NES controller data |
| NES latch | `uo[6]` | NES controller latch |
| NES clock | `uo[7]` | NES controller clock |
| SNES data | `ui[2]` | Gamepad Pmod data (its pin for `ui[6]`) |
| SNES clock | `ui[3]` | Gamepad Pmod clock (its pin for `ui[5]`) |
| SNES latch | `ui[4]` | Gamepad Pmod latch (its pin for `ui[4]`) |

**The Gamepad Pmod does not plug straight in.** Its standard position puts clock and data on `ui[5]` and `ui[6]`, which this peripheral does not read. Use jumper wires for all three signals plus 3.3 V and GND.

`uo[6]` and `uo[7]` carry TinyQV's debug signals until software hands them over, so the NES controller gets no latch or clock before the test program runs.

## Steps

### 1. Prove the processor first

Follow Tiny Tapeout's [TinyQV programmer](https://program.tinyqv.com) to load and run one of the ready-made [example programs](https://github.com/MichaelBell/tinyQV-projects). **Expect** text on the serial console. **If not,** the problem is the board, the QSPI Pmod or the clock, not our peripheral: stop here and fix that.

### 2. Build the test program

Copy `example-project` from the SDK and replace `main.c`:

```c
#include <stdint.h>
#include <csr.h>
#include <gpio.h>
#include <uart.h>

#define RECEIVER 18                                /* 31 for the other copy */
static volatile uint8_t* const pad = (volatile uint8_t*)PERI_BASE_ADDRESS(RECEIVER);

static void bits(uint32_t v, const char* names) {
    for (int i = 0; names[i]; ++i)
        uart_printf("%c", (v >> (7 - i)) & 1 ? names[i] : '.');
}

int main(void) {
    uint32_t last = 0xFFFFFFFF;
    enable_all_outputs();                          /* debug signals off uo[7:6] */
    set_gpio_func(6, RECEIVER);                    /* NES latch */
    set_gpio_func(7, RECEIVER);                    /* NES clock */
    uart_printf("SHaRC receiver test, copy %d\n", RECEIVER);
    while (1) {
        uint32_t std = pad[0], extra = pad[1], snes = pad[2];
        uint32_t now = snes << 16 | extra << 8 | std;
        if (now != last) {                         /* print only when something changes */
            uart_printf("%s  ", snes & 1 ? "SNES" : "NES ");
            bits(std, "ABsSUDLR");                 /* s is Select, S is Start */
            uart_printf("  ");
            bits(extra << 4, "XYlr");
            uart_printf("  %02x %02x %02x\n", (int)std, (int)extra, (int)snes);
            last = now;
        }
        delay_us(5000);
    }
}
```

Run `make`, then load the `.bin` file with the same programmer as step 1.

### 3. One jumper, no controller

An NES controller pulls its data line **low** for a pressed button, so a wire can stand in for it.

| `ui[1]` connected to | Expect on the console |
|---|---|
| 3.3 V | `NES   ........  ....  00 00 00` |
| GND | `NES   ABsSUDLR  ....  ff 00 00` |

Then look at `uo[6]` and `uo[7]` with a logic analyser or scope: a latch pulse 24 µs wide every 204 µs, followed by clock pulses. (The source comments say 12 µs; the hardware makes 24. Controllers accept both.) **If the console is right but the pins are quiet,** the `set_gpio_func` calls did not take effect.

### 4. NES controller

Wire it as in the table. Press each button in turn. **Expect** one letter to light for each, in the order `A B Select Start Up Down Left Right`, and `A` with `Right` together to read `81`.

### 5. SNES controller

Wire the Gamepad Pmod as in the table. **Expect** `SNES` as soon as the controller is connected, `80` for A, and X, Y, L and R in the second column. Unplug it: **expect** `NES`.

Hold three buttons at once and **expect** all of them to disappear until you let one go. The receiver treats three or more as a bad reading and reports none.

### 6. The other copy

Set `RECEIVER` to 31, rebuild and repeat steps 3 to 5 with a few hundred button presses. This copy reads the pins without synchronisers, so an occasional wrong reading here that copy 18 never shows would be a real and interesting result. Write it down either way.

## Results

Fill this in on the day, one row per board, and open a pull request.

| Date | Board and chip | Who | 1 | 2 | 3 | 4 | 5 | 6 | Notes |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |
