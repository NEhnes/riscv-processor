# RISC-V Single-Cycle Processor (RV32I)

A single-cycle RV32I processor written in SystemVerilog, with a test program that finds the maximum value in an array.

## Structure

- `top.sv`: top-level processor (PC, datapath wiring)
- `fetch.sv`, `decode.sv`, `control.sv`, `branch_control.sv`: instruction flow and control
- `alu.sv`, `register_file.sv`: execution and register state
- `instruction_memory.sv`, `data_memory.sv`: ROM and RAM
- `risc_pkg.sv`: opcodes, ALU ops, and control enums
- `test_bench.sv`: clock, reset, and simulation run

## Test Program

`find_maximum_in_array_machine_code.asm` finds the largest value in `[8, -21, 15, -3, 42, 17]` and stores it at data memory address 24. The expected result is 42.

## Running

1. Load `find_maximum_in_array_machine_code.mem` (loaded by `instruction_memory.sv` via `$readmemh`).
2. Compile the `.sv` files and run `test_bench` in a SystemVerilog simulator (e.g., ModelSim/Questa, which produced `vsim.wlf`).
3. Inspect the waveform or memory contents to confirm the stored maximum.
