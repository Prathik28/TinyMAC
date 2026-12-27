# TinyMAC testbench

cocotb testbench for TinyMAC, with a NumPy reference model (`model.py`). The suite has 19 tests: SPI framing and registers, directed and random matrix multiplications, accumulate, overflow, debug bus, BIST (including fault injection), heartbeat and a functional coverage check.

- `test.py`: the tests and the SPI helper
- `tb.v`: testbench wrapper around `tt_um_prathik28_tinymac`
- `model.py`: NumPy reference model
- `fcov.py`: functional coverage bins
- `coverage.sh`: Verilator code coverage

## Requirements

Icarus Verilog plus the Python packages in `requirements.txt` (`pip install -r requirements.txt`). `coverage.sh` also needs Verilator.

## How to run

To run the RTL simulation:

```sh
make -B
```

The number of random matrix cases can be changed with `RANDOM_N` (default 1000 in RTL, 100 in gate-level runs).

To run gate-level simulation, first harden the project (the GDS workflow does this in CI) and copy the generated `{top_module}.v` gate-level netlist to `gate_level_netlist.v`. Then run:

```sh
make -B GATES=yes
```

If you wish to save the waveform in VCD format instead of FST format, edit tb.v to use `$dumpfile("tb.vcd");` and then run:

```sh
make -B FST=
```

This will generate `tb.vcd` instead of `tb.fst`.

## How to view the waveform file

Using GTKWave

```sh
gtkwave tb.fst tb.gtkw
```

Using Surfer

```sh
surfer tb.fst
```

## Functional coverage

Code coverage (below) says which lines ran; functional coverage says which *behaviours*
from the spec were exercised. `fcov.py` defines 53 named bins: every register write
and read class, SPI burst/abort/fast/slow cases, core states, clear vs accumulate runs,
per-PE overflow, operand extremes (-128x-128, 127x127, -128x127), writes while busy,
BIST from register and pin, BIST pass and fail, BIST pin while busy, and all four debug
selections plus the high-impedance case. SPI bins are hit by the `Spi` helper; core,
BIST and debug bins by a per-clock monitor of internal signals (RTL simulation only,
gate-level runs check the SPI bins).

The last test, `test_zz_functional_coverage`, prints the table (also written to
`fcov_report.txt`) and fails if coverage drops below 95 %. Current result: 53/53 = 100 %.

## Coverage

`./coverage.sh` re-runs the whole suite under Verilator and prints line, branch,
expression and toggle coverage (annotated sources land in `cov_annot/`).

Measured when the suite had 17 tests (before `test_bist_pin_ignored_while_busy` and the functional coverage test were added): line 98.3 %, branch 100 %, expression 99.3 %, toggle 97.7 %.
Everything not covered is deliberate or unreachable:

- `uio_in`, `ui_in[7]`, `uo_out[7]`, `ena`: unused or tied off.
- `cycle_cnt[15:11]`: the longest run (BIST) is 1473 cycles, so they cannot toggle.
- the `default:` branch of the BIST FSM: unreachable by construction (formal proves it).
- heartbeat falling edge (needs 2^22 cycles) and three signature bits that are equal in
  the golden and the fault-injected signature.

`test_bist_fail_detected` injects a fault with `dut.user_project...` (RTL only) and is
skipped in gate-level runs.
