# Lab 1: Introduction to Verilog Programming and FPGA Design Flow
This lab introduces basic Verilog programming, Vivado project creation, simulation, and simple combinational circuit design. Students will practise Verilog syntax, use Vivado to simulate digital logic, and complete two hands-on exercises: a 4-bit Arithmetic Logic Unit (ALU) and a BCD to 7-segment display decoder.
## Learning Objectives
- Understand the basic syntax and structure of Verilog modules.
- Practise writing simple combinational logic using operators and case statements.
- Create and manage a Vivado project for simulation.
- Design and verify a 4-bit Arithmetic Logic Unit (ALU).
- Design and verify a BCD to 7-segment display decoder.
- Interpret simulation waveforms and compare them with expected results.
## Prerequisites
- Laptop with Vivado installed and ready to use.
- Basic understanding of binary numbers and hexadecimal representation.
- Basic knowledge of logic gates and Boolean operations.
- Familiarity with Verilog module declaration, input/output ports, and always blocks.
- FPGA board availability if hardware demonstration is expected.
- PYNQ-Z2 board files installed if the PYNQ-Z2 board is used.
# Section 1: Practise Verilog Programming (45–60 min)
Use [HDLBits](https://hdlbits.01xz.net/wiki/Step_one) to practise basic Verilog grammar and strengthen your Verilog programming skills. Focus on module declaration, input/output ports, continuous assignment, always blocks, arithmetic operators, bitwise operators, and case statements.
Suggested practice topics: basic gates, vectors, muxes, adders, and simple combinational modules.
# Section 2: Practise Using the Vivado Tool (45 min)

Set up FPGA board according to the link [FPGA](/tutorials/Vivado_setup.md)
Optional extension: Learn how to use the FPGA board through the Hello World LED Blinker tutorial [LED Blinker](/tutorials/pynqz2-helloworld.md).
For Lab 1, focus first on behavioral simulation. FPGA board programming can be included as an optional extension if time allows.
Recommended Vivado workflow:
1. Create a new Vivado project.
2. Select the correct FPGA board or device.
3. Add the Verilog design source file.
4. Add the Verilog testbench as a simulation source.
5. Run behavioral simulation.
6. Inspect the waveform and compare it with expected results.
7. Optional: run synthesis, implementation, generate bitstream, and program the FPGA board.
# Section 3: Design Exercises (90 min)
## Section 3.1: Basic 4-Bit Arithmetic Logic Unit (ALU)
### (1) Description
Design and implement a **4-bit Arithmetic Logic Unit (ALU)** module. The ALU should accept two 4-bit operands, accept a 3-bit opcode, produce a 4-bit result, and generate a zero flag output.
The module must perform the following operations based on the opcode. Subtraction is treated as unsigned 4-bit subtraction. Overflow can be ignored, and only the lower 4 bits should be kept.
| Opcode | Operation | Description |
|--------|-----------|-------------|
| 000 | ADD | `result = A + B` |
| 001 | SUB | `result = A - B` |
| 010 | AND | `result = A & B` |
| 011 | OR | `result = A | B` |
| 100 | XOR | `result = A ^ B` |
| 101, 110, 111 | Default | `result = 0000` |
### (2) Task
Create a module with the following interface:
- Inputs:
  - `A` (4-bit input)
  - `B` (4-bit input)
  - `opcode` (3-bit input)
- Outputs:
  - `result` (4-bit output)
  - `zero_flag` (1-bit output)
Implementation requirements:
- Use a `case` statement to select the ALU operation.
- Set `zero_flag = 1` when `result == 4'b0000`.
- Set `zero_flag = 0` for all non-zero results.
- Define default behavior for unused opcode values.
### (3) Concepts Covered
- `case` statements
- Arithmetic operators: `+`, `-`
- Bitwise operators: `&`, `|`, `^`
- Conditional logic
- Simple status flag generation
### (4) Testbench Requirements
- Test addition, subtraction, AND, OR, and XOR operations.
- Test zero result generation, for example `A = 3`, `B = 3`, `opcode = 001` should produce `result = 0` and `zero_flag = 1`.
- Test invalid opcode behavior for `101`, `110`, and `111`.
- Capture and review the simulation waveform.
### (5) Extension Challenges
- Add a carry-out flag or overflow flag.
- Add shift-left and shift-right operations.
- Expand the ALU from 4-bit to 8-bit.
- Create a parameterized ALU width using Verilog parameters.
## Section 3.2: Intermediate BCD to 7-Segment Display Decoder
### (1) Description
Design and implement a **BCD to 7-segment display decoder**. The system should accept a 4-bit Binary Coded Decimal (BCD) input and decode it into seven output signals that drive a 7-segment display: `a`, `b`, `c`, `d`, `e`, `f`, and `g`.

For this lab, assume a **common cathode** 7-segment display where logic `1` means the segment is ON and logic `0` means the segment is OFF. Example: for digit `0`, segments `a`, `b`, `c`, `d`, `e`, and `f` should be ON, while segment `g` should be OFF.
### (2) Task
Create a module that takes a 4-bit BCD input from `0000` to `1001` and produces seven output signals: `a`, `b`, `c`, `d`, `e`, `f`, and `g`.
Develop the truth table for digits `0–9` and map the logic to the seven output segments. Implement the decoding using Boolean expressions, combinational logic, or a `case` statement structure.
For invalid BCD inputs from `1010` to `1111`, define a default behavior such as turning all segments OFF.
### (3) Testbench Requirements
- Test all valid BCD inputs from `0` to `9`.
- Test invalid inputs from `10` to `15`.
- Check that the simulation waveform matches the expected segment pattern.
- Document the truth table used for verification.
### (4) Challenges
- Correctly derive and verify the truth table for all valid decimal digits.
- Handle invalid BCD inputs appropriately.
- Consider logic minimization using Boolean simplification techniques.
- Discuss the difference between common anode and common cathode displays.
- Validate the design using simulation tools.
### (5) Extension Challenges
- Derive simplified Boolean expressions for each segment output.
- Compare common cathode and common anode display logic.
- Modify the design to support both display types using a parameter.
- Add a simple display test pattern for all segments ON and all segments OFF.

# Section 4: Expected Deliverables
- Verilog source file for the 4-bit ALU.
- Verilog source file for the BCD to 7-segment display decoder.
- Testbench files for both modules.
- Simulation waveform screenshots showing correct behavior.
- Short explanation of opcode behavior and zero flag logic.
- Truth table for the BCD to 7-segment decoder.
- Optional: FPGA board demonstration screenshot or short video if hardware testing is included.
# Section 5: Assessment Checklist
| Assessment Criteria | Expected Outcome |
|---------------------|------------------|
| Verilog syntax | Code compiles without syntax errors. |
| ALU functionality | All required opcode operations work correctly. |
| Zero flag logic | `zero_flag` is asserted only when `result` is zero. |
| Decoder functionality | Correct segment outputs are generated for digits `0–9`. |
| Invalid input handling | Default behavior is clearly defined and implemented. |
| Testbench quality | Normal cases, edge cases, and invalid cases are covered. |
| Simulation result | Waveform matches the expected behavior. |
| Code readability | Module names, comments, indentation, and signal names are clear. |


