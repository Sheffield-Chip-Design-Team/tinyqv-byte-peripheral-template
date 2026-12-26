# Tests

[cocotb](https://docs.cocotb.org/en/stable/) tests, run with Icarus Verilog 12 or earlier. The versions in `requirements.txt` matter: the tests need cocotb 1.9.

`test_nes` presses random buttons on a model NES controller (`nes.py`) and checks the registers through the SPI test harness (`tqv.py`). The SNES path is not covered here: it was checked on an FPGA.

```sh
pip install -r requirements.txt
make -B
```

The waveform is written to `tb.vcd`. Open it with `gtkwave tb.vcd tb.gtkw`, or with [Surfer](https://surfer-project.org).

To test the finished layout instead of the RTL, harden the project, copy its gate-level netlist here as `gate_level_netlist.v`, and run `make -B GATES=yes`. The `gds` workflow does this automatically.
