# RV32I RISC-V Core with a Custom Bit-Manipulation Extension: RTL to 45 nm Layout

A single-cycle RV32I processor with six custom instructions, taken from Verilog RTL through synthesis, place and route, and Calibre DRC/LVS on FreePDK45 (45 nm).

Course project for EECE 7353 VLSI Design, Northeastern University, Fall 2026.

<p align="center"><img src="docs/rv32i_core_layout.png" width="560" alt="Routed layout of rv32i_core"></p>

## Results

| | |
|---|---|
| Technology | FreePDK45 (45 nm), OSU `gscl45nm` standard cells |
| Clock | 5 ns (200 MHz), post-route worst slack +0.114 ns, 0 violating paths |
| Die / core | 242.3 × 242.3 µm (0.059 mm²) / 222.3 × 222.3 µm |
| Cell area | 23,763 µm² after layout (7,849 cells), 48% utilization |
| Transistors | 65,242 (from LVS) |
| Calibre DRC | 0 violations |
| Calibre LVS | CORRECT (165 ports, 34,930 nets) |
| RTL / gate-level tests | 21/21 and 14/14 pass |
| UVM functional coverage | 100% (55/55 bins) |
| Custom extension | +3.1% area, +4.9% power; Hamming workload 1.57× faster with 33% less energy |

## Instruction set

- **RV32I subset:** ADD, SUB, AND, OR, XOR, SLL, SRL, SRA, SLT, their immediate forms, LW, SW, BEQ, BNE, BLT, BGE, JAL, JALR, LUI, AUIPC
- **Custom (opcode `0001011`):**

| Instruction | Result | funct3 |
|---|---|---|
| CLZ rs1 | leading zeros | 000 |
| CTZ rs1 | trailing zeros | 001 |
| CPOP rs1 | number of 1 bits | 010 |
| HAMDIST rs1, rs2 | bits where rs1 and rs2 differ | 011 |
| BREV rs1 | bit-reversed rs1 | 100 |
| AVG rs1, rs2 | (rs1 + rs2) >> 1 without overflow | 101 |

## Architecture

![Datapath](docs/datapath.png)

Eight Verilog-2001 modules: `rv32i_core`, `control`, `alu_control`, `alu`, `bitmanip`, `imm_gen`, `branch_unit`, `regfile`.

Design choices:
- two-level decode
- one popcount shared by CPOP and HAMDIST
- BREV as pure wiring
- AVG as a 33-bit add
- a synchronous PC reset, because the library has no tie cells

## Verification

- **Module testbenches:** self-checking SystemVerilog testbenches compare each module against an independent reference model (125k+ checks).
- **Lockstep core testbench:** a golden ISA model runs beside the core and compares the PC, all registers and every store each cycle.
- **Test programs:** a Python assembler and generators build directed, random and benchmark programs.
- **Mutation tests:** planted bugs confirm the tests fail when they should.
- **UVM:** constrained-random stimulus with functional coverage, closed to 100%.
- **Gate-level simulation:** the synthesized netlist passes the same programs.

![Waveform](docs/waveform.png)

## Flow

Cadence Xcelium → Genus → Innovus → Siemens Calibre (DRC/LVS), all scripted in Tcl.

![Clock sweep](docs/clock_sweep.png)

### Debugging DRC and LVS

Innovus reported a clean layout, but the first Calibre DRC on the exported GDS found about 3 million violations. None came from the RTL. The fixes were:
- a new GDS layer map and cell layouts re-exported from Virtuoso
- FILL cells to close well gaps
- excluding four cell layouts that break DRC or LVS
- corrected transistor netlists for LVS
- design changes to work without tie cells

## Evaluating the custom extension

A baseline core built without the extension was synthesized and run on the same workloads.

![Cycles per operation](docs/cycles_per_op.png)

![Workload energy](docs/workload_energy.png)

Power was computed in Genus from gate-level VCD switching activity.

![Area vs estimate](docs/area_vs_estimate.png)

## Tools

Cadence Xcelium 26.03, Genus 26.10, Innovus 26.10, Virtuoso; Siemens Calibre 2019.4; Python; Tcl.
