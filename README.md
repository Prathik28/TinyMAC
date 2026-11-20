![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/formal/badge.svg)

# TinyMAC: 2x2 INT8 systolic accelerator

A small matrix-multiply accelerator for Tiny Tapeout (GF180MCU, 2x2 tiles, 20 MHz): multiplies a 2x4 INT8 matrix by a 4x2 INT8 matrix over an SPI register interface, with overflow detection, a built-in self-test and a debug bus.

- [Read the documentation for project](docs/info.md): how it works, register map, how to test, bring-up checklist
- `src/`: Verilog (SPI slave, register file, compute core, PEs, BIST, top level)
- `test/`: cocotb testbench (19 tests) and NumPy model (`make`), coverage script (`./coverage.sh`)
- `formal/`: SymbiYosys proofs (`sby -f tinymac.sby`)

## Status

Design complete and verified: RTL simulation, gate-level simulation of the hardened netlist, formal proofs and the GDS build all run in CI. It has not been fabricated yet; the bring-up checklist is in [docs/info.md](docs/info.md).

## Key features

- Output-stationary 2x2 array of INT8 multiply-accumulate units with 20-bit accumulators; a run takes 7 clock cycles
- SPI mode 0 register interface (A/B matrices, control, status, results, cycle counter)
- Sticky overflow flag
- Built-in self-test: LFSR operand generator, MISR, golden signature 0xB003
- 8-bit debug bus for silicon bring-up

## About Tiny Tapeout

Tiny Tapeout is an educational project that makes it cheaper and easier to get digital and analog designs manufactured on a real chip. Learn more at https://tinytapeout.com.

- [FAQ](https://tinytapeout.com/faq/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
- [Build your design locally](https://www.tinytapeout.com/guides/local-hardening/)
- [Join the community](https://tinytapeout.com/discord)
