# SWYNEX Technologies – VLSI Design Internship

## Task 2: Write Verilog

**Project:** Digital Controller

**Tool Used:** EDA Playground

**Simulator:** Icarus Verilog

**Design Language:** Verilog HDL

**Description:**

This task implements a simple combinational digital controller using Verilog HDL. The controller produces an output based on reset, enable, input_a and input_b.

## 1. Logic Specification

The Boolean expression used is:

`Y = (~reset) & enable & input_a & input_b`

**Logic operation:**
- When reset = 1, output Y = 0.
- When enable = 0, output Y = 0.
- When input_a or input_b = 0, output Y = 0.
- Output Y = 1 only when reset = 0, enable = 1, input_a = 1 and input_b = 1.

The design is combinational logic and does not use a clock signal.

## 2. Implementation

The digital controller was implemented using a synthesizable Verilog module named `digital_controller`.

The design was written and simulated using EDA Playground with the Icarus Verilog simulator.

## 3. Validation and Testing

A testbench was created to verify the controller.

The validation included:
- 16 normal test cases based on the supplied practice data.
- T17: Unknown input (`X`) simulation test.
- T18: High-impedance input (`Z`) simulation test.

**Simulation result:**
- Total test cases passed: 18
- Total test cases failed: 0

The waveform was also observed using EPWave.

## 4. Assumptions

- Reset is treated as active-high.
- The controller uses combinational logic.
- Inputs are expected to be binary values (0 or 1).
- The supplied practice data is used for functional verification.

## 5. Limitations

- This is a simulated digital controller, not a hardware implementation.
- T17 and T18 check unknown and high-impedance simulation values; they do not validate missing or invalid CSV fields.
- No clocked or sequential behaviour is implemented.

## 6. Files Included

- `digital_controller.v.txt` – Verilog design source
- `testbench.v.txt` – Verilog testbench
- `Evidence/` – Simulation output, code and waveform screenshots

## 7. Workflow

1. Reviewed the supplied practice data.
2. Implemented the Boolean logic using Verilog HDL.
3. Created a testbench for functional verification.
4. Simulated the design using Icarus Verilog.
5. Checked the simulation output and waveform.
6. Recorded the validation evidence.

## 8. Conclusion

The digital controller was successfully implemented and simulated. All 18 simulation checks passed with zero failures.