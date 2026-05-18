# EE272 Design Project — DNN Hardware Accelerator

**Stanford EE272: Design of VLSI Circuits and Systems**
**Authors:** Erik Kizior & Lindsay Falk

---

## Overview

This repository contains the full semester-long design project for EE272, which builds a **systolic-array-based DNN hardware accelerator** capable of running ResNet-18 inference. The project follows the complete ASIC design flow — from initial architecture exploration all the way through physical tape-out readiness — and concludes with a custom analog design exercise.

The accelerator is a 4×4 systolic array (scalable to 16×16) operating on 16-bit fixed-point activations and weights, targeting the SkyWater 130nm open-source PDK for digital logic and TSMC 65nm for analog components.

---

## Project Structure

```
ee272-project/
├── hw1/    Design space exploration (Interstellar optimizer)
├── hw2/    RTL implementation of individual accelerator blocks
├── hw3/    RTL top-level integration and full-system verification
├── hw4/    High-Level Synthesis (HLS) using Siemens Catapult
├── hw5/    HLS performance optimization (pipelining, unrolling)
├── hw6/    Logic synthesis with Synopsys DC + mflowgen
├── hw7/    Place & route and signoff with Cadence Innovus
└── hw8/    Custom analog design in Cadence Virtuoso
```

---

## Homework Breakdown

### HW1 — Design Space Exploration

**Goal:** Identify the optimal hardware architecture for a systolic-array CNN accelerator under a 2 mm² area constraint targeting ResNet-18.

**Approach:** Uses the [Interstellar optimizer](https://code.stanford.edu/ee272/ee272-interstellar) — a Halide-based tool for DNN dataflow analysis and energy/area modeling. A custom Python sweep (`exploration_script.py`) iterates over PE counts (16, 64, 256), register file sizes (16–512 B), and global buffer sizes (8 KB–512 KB) for each ResNet-18 convolutional layer.

**Architecture explored:** 3-level memory hierarchy (register file → global buffer → DRAM), C|K dataflow with optional replication.

**Key files:**
- `exploration_script.py` — Design space sweep driver
- `fixed_dataflow_evaluation.py`, `full_energy_computation.py` — Targeted analysis scripts
- `dataflow/` — Interstellar JSON schedule/dataflow configs
- `exploration_results/`, `layer_comparison/`, `energy_computation_*/` — Raw optimizer output

---

### HW2 — RTL Block Design

**Goal:** Implement the individual hardware building blocks of the accelerator in Verilog, each with dedicated unit tests.

**Tool:** Synopsys VCS

**Modules implemented (`dnn-accelerator-unit-rtl/verilog/`):**

| Module | Description |
|--------|-------------|
| `mac.v` | Multiply-accumulate unit (16-bit inputs, 32-bit output, registered) |
| `systolic_array.v` | PE grid — the core computation engine |
| `systolic_array_with_skew.v` | Systolic array with input skew support |
| `skew_registers.v` | Input skew registers for feeding the systolic array |
| `fifo.v`, `SizedFIFO.v` | FIFOs for data streaming |
| `double_buffer.v` | Ping-pong double buffer |
| `accumulation_buffer.v` | Output accumulation buffer |
| `aggregator.v`, `deaggregator.v` | Data width serialization / deserialization |
| `adr_gen_sequential.v` | Sequential address generator |
| `ifmap_radr_gen.v` | Input feature map read address generator |
| `ram_sync_1r1w.v` | Synchronous 1R1W SRAM |

**Key files:**
- `tests/` — Verilog testbenches for each module
- `cpp/` — Golden C++ reference implementations (`conv_gold.cpp`, `conv_gold_tiled.cpp`)
- `data/` — Test data (ifmap, weights, expected ofmap) for 3 small conv layers
- `Makefile`, `autograder.py` — Build and test automation

---

### HW3 — Top-Level RTL Integration

**Goal:** Connect all HW2 blocks into a complete, verified top-level `conv` module and validate it against real ResNet-18 convolutional layer data.

**Tool:** Synopsys VCS

**Top-level interface (ready-valid handshake):**
- `ifmap` channel — input feature map streaming in
- `weight` channel — weight streaming in
- `ofmap` channel — output feature map streaming out
- `config` channel — layer configuration (dimensions, tiling params)

**New modules added (`verilog/`):**
- `conv.v` — Top-level module; wires systolic array, double buffers, address generators, and FIFOs
- `conv_controller.v` — Control FSM; orchestrates weight loading, input streaming, and output draining

**Key files:**
- `tests/conv_tb.v`, `tests/layer_params.v` — Parameterized top-level testbench
- `layers/` — JSON parameter files for all 8 ResNet-18 conv layers (conv1 through conv5) plus associated data files
- `json_to_parameters.py` — Converts layer JSON to Verilog `` `define `` format
- `simulation_report.csv` — Verification results across all layers

---

### HW4 — High-Level Synthesis

**Goal:** Re-implement the HW3 accelerator in HLS C++ using Siemens Catapult, then verify behavioral equivalence with C-sim and RTL-sim.

**Tools:** Siemens Catapult HLS, Synopsys VCS

**HLS source (`src/`):**

| File | Description |
|------|-------------|
| `Conv.cpp` | Top-level HLS design |
| `SystolicArray.h`, `SystolicArrayCore.h` | Systolic array in C++ |
| `ProcessingElement.h` | Individual PE implementation |
| `InputDoubleBuffer.h`, `WeightDoubleBuffer.h` | Double buffers |
| `Fifo.h`, `Serializer.h`, `Deserializer.h` | Supporting datapath components |
| `conv.h` | Design parameters (array dimensions, buffer sizes, precision) |

**Key files:**
- `scripts/` — Catapult TCL scripts for synthesis and simulation of each module
- `tutorial/` — Catapult tutorial labs 1–7 (pipelining, memory, loop transforms)
- `layers/`, `compare/` — ResNet-18 layer parameters and golden data for verification

---

### HW5 — HLS Optimization

**Goal:** Optimize the HW4 HLS design to minimize execution cycles. Target platform: 16×16 systolic array running all ResNet-18 layers with fixed tiling.

**Optimization techniques applied:**
- Loop pipelining (`#pragma hls pipeline`)
- Loop unrolling (`#pragma hls unroll`)
- Memory word-width tuning
- Stage replication and interleaving

**Default memory configuration:**
- Input buffer: 4096-entry × 128-bit
- Weight buffer: 8192-entry × 128-bit
- Accumulation buffer: 256-entry × 32-bit

**Key files:**
- `rsc/HW5_SPEC.md` — Assignment spec with per-layer tiling table and I/O bandwidth requirements
- `erik_kizior-lindsay_falk.pdf` — Submitted design report

---

### HW6 — Logic Synthesis

**Goal:** Synthesize the RTL through logic synthesis using Synopsys Design Compiler (DC) with the SkyWater 130nm PDK, managed by the mflowgen ASIC flow framework.

**Tools:** Synopsys DC, mflowgen, SkyWater 130nm PDK, OpenRAM (SRAM compiler)

**Custom SRAM macros (`custom_sram_wrappers/`):**

| SRAM | Dimensions | Purpose |
|------|-----------|---------|
| `sram_4096_128_1rw1r_input` | 4096 × 128-bit | Input feature map buffer |
| `sram_8192_128_1rw1r_weight` | 8192 × 128-bit | Weight buffer |
| `sram_256_32_1w1r_accum` | 256 × 32-bit | Accumulation buffer |

**Key files:**
- `ConvVerilog/design/construct.py` — mflowgen graph definition (ADK + SRAM + RTL → DC synthesis + VCS sim)
- `ConvVerilog/graph.pdf` — Visual of the mflowgen DAG
- `GcdUnit/`, `SramUnit/` — Pipe-cleaner flows for learning mflowgen
- `verilog_staff_sol/` — Staff reference RTL (`conv_optimized.v`, `conv_controller_optimized.v`)

---

### HW7 — Place & Route and Signoff

**Goal:** Run the complete RTL-to-GDS flow using Cadence Innovus: floorplanning, power planning, placement, clock tree synthesis (CTS), routing, and signoff (timing, power, DRC, LVS).

**Tools:** Cadence Innovus, mflowgen, Synopsys PrimeTime (timing/power), Mentor Calibre (GDS merge, LVS), open-magic, netgen

**Physical design parameters:**
- Target utilization density: 55%
- Clock target: 10–20 ns (50–100 MHz)
- SRAM floorplan: 12 macros total (4× 4 KB input/weight + 8× 1 KB accumulation)
- PDK: SkyWater 130nm

**mflowgen steps (`ConvVerilog/design/construct.py`):**
```
init → power → place → cts → postcts_hold → route → postroute → signoff → gdsmerge → pt-timing → pt-power → [drc] → [lvs]
```

**Key files:**
- `ConvVerilog/DESCRIPTION.md` — Full task description (floorplan, power, CTS, pin assignment, signoff)
- `ConvVerilog/flow.sh`, `signoff.sh`, `branch.sh` — Flow execution scripts
- `HW7_SUBMISSION_CHECKLIST.md` — Deliverables checklist (GDS, area/timing/power/DRC/LVS reports)
- `erik_kizior-lindsay_falk.pdf` — Submitted design report

---

### HW8 — Custom Analog Design

**Goal:** Design a custom analog building block from schematic through layout: a ring voltage-controlled oscillator (VCO) built from custom inverter cells.

**Tools:** Cadence Virtuoso IC 6.18, Spectre (circuit simulator), Mentor Calibre (DRC/LVS)
**PDK:** TSMC 65nm

**Cells in `ee272/` Virtuoso library:**

| Cell | Description |
|------|-------------|
| `myinv_1x` | Custom 1× inverter: schematic, layout, symbol |
| `ring_vco` | Ring VCO: schematic, layout, symbol |
| `ring_vco_2` | Second ring VCO iteration |
| `TB_inv` | Inverter testbench |
| `TB_ring_osc`, `TB_ring_osc_sym` | Ring oscillator testbenches |

**Key files:**
- `ee372_start.sh` — Loads Cadence modules (`ic/6.18.330`, `spectre/21.10.824`, `calibre/2024.1_36`) and launches Virtuoso
- `calibre/drc_runset`, `calibre/lvs_runset` — Calibre DRC/LVS runsets
- `cds.lib` — Cadence library manager configuration
- `.cdsinit`, `.cdsenv` — Cadence environment initialization

**Starting Virtuoso:**
```bash
cd hw8
source ee372_start.sh
```

---

## Tools & Technologies Summary

| Design Stage | Tools | Languages / Formats |
|---|---|---|
| Design space exploration | Interstellar optimizer | Python, JSON |
| RTL simulation | Synopsys VCS | Verilog / SystemVerilog |
| High-Level Synthesis | Siemens Catapult HLS | C++ (with Catapult pragmas) |
| Logic synthesis | Synopsys Design Compiler | TCL, Verilog |
| ASIC flow management | mflowgen | Python |
| Place & route | Cadence Innovus | TCL |
| Timing / power signoff | Synopsys PrimeTime | TCL |
| DRC / LVS | Mentor Calibre, open-magic, netgen | TCL |
| Analog design | Cadence Virtuoso + Spectre | Virtuoso schematic/layout, SKILL |
| Digital PDK | SkyWater 130nm | — |
| Analog PDK | TSMC 65nm | — |

---

## Design Flow Summary

```
HW1: Architecture exploration (Interstellar)
      ↓
HW2: Block-level RTL (Verilog, VCS)
      ↓
HW3: Top-level RTL integration + verification (Verilog, VCS)
      ↓
HW4: HLS re-implementation (Catapult C++)
      ↓
HW5: HLS optimization (pipeline, unroll, memory tuning)
      ↓
HW6: Logic synthesis (Synopsys DC, mflowgen, SkyWater 130nm)
      ↓
HW7: Place & route + signoff → GDS (Cadence Innovus)
      ↓
HW8: Custom analog design (Virtuoso, TSMC 65nm) [parallel track]
```
