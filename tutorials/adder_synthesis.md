# Synthesis Example - Adders
## Learning Objective
By completing this lab, students will implement, simulate, synthesize, and compare three 8-bit adder architectures on the Zynq-7020 FPGA fabric used by the PYNQ-Z2 board. Students will evaluate how different adder architectures affect logic resource utilization and critical path delay, and use the results to make informed architectural design decisions.
## Background
In this lab, you will compare three common adder architectures:

| Adder Architecture | Description |
|------|---------------------------------------|
| Ripple Carry Adder (RCA) | Uses a chain of full adders. Each carry output feeds the next stage, so the carry ripples serially from the least significant bit to the most significant bit. |
| Carry Lookahead Adder (CLA) | Uses generate and propagate logic to compute carry signals in parallel, reducing theoretical carry propagation delay. |
| Carry Select Adder (CSA) | Pre-computes upper-half sums for both possible carry-in values and selects the correct result using a multiplexer. |


## Student Tasks
1. Implement the Ripple Carry Adder, Carry Lookahead Adder, and Carry Select Adder in Verilog.
2. Run simulation using the provided testbench and verify functional correctness.
3. Synthesize and implement each design in Vivado.
4. Record logic utilization, especially LUT usage.
5. Analyze the critical path delay after implementation.
6. Compare the area and timing trade-offs among the three architectures.
## 1. Ripple Carry Adder
```
`timescale 1ns / 1ps

module full_adder (
    input  wire a,
    input  wire b,
    input  wire cin,
    output wire sum,
    output wire cout
);
    assign sum  = a ^ b ^ cin;
    assign cout = (a & b) | (b & cin) | (a & cin);
endmodule


module ripple_carry_adder_8bit (
    input  wire [7:0] A,       // Operand A
    input  wire [7:0] B,       // Operand B
    input  wire       Cin,     // Carry-in
    output wire [7:0] Sum,     // 8-bit Sum
    output wire       Cout,    // Carry-out
    output wire       Overflow // Signed overflow flag
);
    wire [7:0] carry;  // Internal carry chain

    // Instantiate 8 full adder cells
    full_adder FA0 (.a(A[0]), .b(B[0]), .cin(Cin),      .sum(Sum[0]), .cout(carry[0]));
    full_adder FA1 (.a(A[1]), .b(B[1]), .cin(carry[0]), .sum(Sum[1]), .cout(carry[1]));
    full_adder FA2 (.a(A[2]), .b(B[2]), .cin(carry[1]), .sum(Sum[2]), .cout(carry[2]));
    full_adder FA3 (.a(A[3]), .b(B[3]), .cin(carry[2]), .sum(Sum[3]), .cout(carry[3]));
    full_adder FA4 (.a(A[4]), .b(B[4]), .cin(carry[3]), .sum(Sum[4]), .cout(carry[4]));
    full_adder FA5 (.a(A[5]), .b(B[5]), .cin(carry[4]), .sum(Sum[5]), .cout(carry[5]));
    full_adder FA6 (.a(A[6]), .b(B[6]), .cin(carry[5]), .sum(Sum[6]), .cout(carry[6]));
    full_adder FA7 (.a(A[7]), .b(B[7]), .cin(carry[6]), .sum(Sum[7]), .cout(carry[7]));

    assign Cout     = carry[7];
    // Signed overflow: carry into MSB != carry out of MSB
    assign Overflow = carry[6] ^ carry[7];

endmodule

```
## 2. Carry Lookahead Adder
The Carry Lookahead Adder reduces carry propagation delay by computing carry signals using generate and propagate logic.
```
`timescale 1ns / 1ps
module carry_lookahead_adder_8bit (
    input  wire [7:0] A,       // Operand A
    input  wire [7:0] B,       // Operand B
    input  wire       Cin,     // Carry-in
    output wire [7:0] Sum,     // 8-bit Sum
    output wire       Cout,    // Carry-out
    output wire       Overflow // Signed overflow flag
);
    // ---- Generate and Propagate signals ----
    wire [7:0] G;  // G[i] = A[i] & B[i]  (generate)
    wire [7:0] P;  // P[i] = A[i] ^ B[i]  (propagate)

    assign G = A & B;
    assign P = A ^ B;

    // ---- Carry computation (lookahead) ----
    wire [8:0] C;  // C[0]=Cin, C[1..8]=computed carries
    assign C[0] = Cin;
    assign C[1] = G[0] | (P[0] & C[0]);
    assign C[2] = G[1] | (P[1] & G[0]) | (P[1] & P[0] & C[0]);
    assign C[3] = G[2] | (P[2] & G[1]) | (P[2] & P[1] & G[0])
                       | (P[2] & P[1] & P[0] & C[0]);
    assign C[4] = G[3] | (P[3] & G[2]) | (P[3] & P[2] & G[1])
                       | (P[3] & P[2] & P[1] & G[0])
                       | (P[3] & P[2] & P[1] & P[0] & C[0]);
    assign C[5] = G[4] | (P[4] & G[3]) | (P[4] & P[3] & G[2])
                       | (P[4] & P[3] & P[2] & G[1])
                       | (P[4] & P[3] & P[2] & P[1] & G[0])
                       | (P[4] & P[3] & P[2] & P[1] & P[0] & C[0]);
    assign C[6] = G[5] | (P[5] & G[4]) | (P[5] & P[4] & G[3])
                       | (P[5] & P[4] & P[3] & G[2])
                       | (P[5] & P[4] & P[3] & P[2] & G[1])
                       | (P[5] & P[4] & P[3] & P[2] & P[1] & G[0])
                       | (P[5] & P[4] & P[3] & P[2] & P[1] & P[0] & C[0]);
    assign C[7] = G[6] | (P[6] & G[5]) | (P[6] & P[5] & G[4])
                       | (P[6] & P[5] & P[4] & G[3])
                       | (P[6] & P[5] & P[4] & P[3] & G[2])
                       | (P[6] & P[5] & P[4] & P[3] & P[2] & G[1])
                       | (P[6] & P[5] & P[4] & P[3] & P[2] & P[1] & G[0])
                       | (P[6] & P[5] & P[4] & P[3] & P[2] & P[1] & P[0] & C[0]);
    assign C[8] = G[7] | (P[7] & C[7]);

    // ---- Sum computation ----
    assign Sum = P ^ C[7:0];

    assign Cout     = C[8];
    assign Overflow = C[7] ^ C[8];  // Signed overflow

endmodule
```

## 3. Carry Select Adder
The Carry Select Adder improves speed by computing two possible upper-half sums in parallel, one assuming carry-in equals 0 and the other assuming carry-in equals 1. The final upper-half result is selected after the lower-half carry is known.
```
module rca_4bit (
    input  wire [3:0] A,
    input  wire [3:0] B,
    input  wire       Cin,
    output wire [3:0] Sum,
    output wire       Cout
);
    wire [3:0] c;
    assign {c[0], Sum[0]} = A[0] + B[0] + Cin;
    assign {c[1], Sum[1]} = A[1] + B[1] + c[0];
    assign {c[2], Sum[2]} = A[2] + B[2] + c[1];
    assign {c[3], Sum[3]} = A[3] + B[3] + c[2];
    assign Cout = c[3];
endmodule


module carry_select_adder_8bit (
    input  wire [7:0] A,
    input  wire [7:0] B,
    input  wire       Cin,
    output wire [7:0] Sum,
    output wire       Cout,
    output wire       Overflow
);
    // Lower half: single 4-bit adder
    wire [3:0] sum_lo;
    wire       cout_lo;
    rca_4bit LOWER (
        .A(A[3:0]), .B(B[3:0]), .Cin(Cin),
        .Sum(sum_lo), .Cout(cout_lo)
    );

    // Upper half: two 4-bit adders (Cin=0 and Cin=1)
    wire [3:0] sum_hi_0, sum_hi_1;
    wire       cout_hi_0, cout_hi_1;
    rca_4bit UPPER_0 (
        .A(A[7:4]), .B(B[7:4]), .Cin(1'b0),
        .Sum(sum_hi_0), .Cout(cout_hi_0)
    );
    rca_4bit UPPER_1 (
        .A(A[7:4]), .B(B[7:4]), .Cin(1'b1),
        .Sum(sum_hi_1), .Cout(cout_hi_1)
    );

    // Mux based on lower carry-out
    assign Sum[3:0] = sum_lo;
    assign Sum[7:4] = cout_lo ? sum_hi_1  : sum_hi_0;
    assign Cout     = cout_lo ? cout_hi_1 : cout_hi_0;

    // Overflow: carry into MSB XOR carry out of MSB
    wire carry_into_msb;
    assign carry_into_msb = cout_lo ? sum_hi_1[3]  : sum_hi_0[3];  // not direct; use C[6] equivalent
    assign Overflow = (cout_lo ? cout_hi_1 : cout_hi_0) ^
                      (cout_lo ? sum_hi_1[3] ^ A[7] ^ B[7] : sum_hi_0[3] ^ A[7] ^ B[7]);

endmodule

```

## 4. Testbench for RCA, CLA, and CSA
The following testbench instantiates all three adder designs and applies a set of corner-case and representative input vectors. The testbench checks whether the sum and carry-out values match the expected reference result.
```
`timescale 1ns / 1ps

module tb_adders_8bit;

    // ---- DUT Signals ----
    reg  [7:0] A, B;
    reg        Cin;

    // RCA outputs
    wire [7:0] rca_Sum;
    wire       rca_Cout, rca_Overflow;

    // CLA outputs
    wire [7:0] cla_Sum;
    wire       cla_Cout, cla_Overflow;

    // CSA outputs
    wire [7:0] csa_Sum;
    wire       csa_Cout, csa_Overflow;

    // Expected reference
    reg  [8:0] expected;

    integer pass_count = 0;
    integer fail_count = 0;
    integer i;

    // ---- Instantiate DUTs ----
    ripple_carry_adder_8bit   RCA (
        .A(A), .B(B), .Cin(Cin),
        .Sum(rca_Sum), .Cout(rca_Cout), .Overflow(rca_Overflow)
    );

    carry_lookahead_adder_8bit CLA (
        .A(A), .B(B), .Cin(Cin),
        .Sum(cla_Sum), .Cout(cla_Cout), .Overflow(cla_Overflow)
    );

    carry_select_adder_8bit   CSA (
        .A(A), .B(B), .Cin(Cin),
        .Sum(csa_Sum), .Cout(csa_Cout), .Overflow(csa_Overflow)
    );

    // ---- Task: apply vectors and check ----
    task apply_and_check;
        input [7:0] a_in, b_in;
        input       cin_in;
        begin
            A = a_in; B = b_in; Cin = cin_in;
            #10;
            expected = {1'b0, A} + {1'b0, B} + Cin;

            if (rca_Sum !== expected[7:0] || rca_Cout !== expected[8]) begin
                $display("FAIL RCA  | A=%0d B=%0d Cin=%0d | Got Sum=%0d Cout=%0b | Exp Sum=%0d Cout=%0b",
                         A, B, Cin, rca_Sum, rca_Cout, expected[7:0], expected[8]);
                fail_count = fail_count + 1;
            end else pass_count = pass_count + 1;

            if (cla_Sum !== expected[7:0] || cla_Cout !== expected[8]) begin
                $display("FAIL CLA  | A=%0d B=%0d Cin=%0d | Got Sum=%0d Cout=%0b | Exp Sum=%0d Cout=%0b",
                         A, B, Cin, cla_Sum, cla_Cout, expected[7:0], expected[8]);
                fail_count = fail_count + 1;
            end else pass_count = pass_count + 1;

            if (csa_Sum !== expected[7:0] || csa_Cout !== expected[8]) begin
                $display("FAIL CSA  | A=%0d B=%0d Cin=%0d | Got Sum=%0d Cout=%0b | Exp Sum=%0d Cout=%0b",
                         A, B, Cin, csa_Sum, csa_Cout, expected[7:0], expected[8]);
                fail_count = fail_count + 1;
            end else pass_count = pass_count + 1;
        end
    endtask

    // ---- Stimulus ----
    initial begin
        $display("=== 8-bit Adder Testbench ===");
        $dumpfile("tb_adders_8bit.vcd");
        $dumpvars(0, tb_adders_8bit);

        // Corner cases
        apply_and_check(8'd0,   8'd0,   1'b0);   // All zeros
        apply_and_check(8'd255, 8'd255, 1'b1);   // Max overflow
        apply_and_check(8'd127, 8'd1,   1'b0);   // 0x7F + 1
        apply_and_check(8'd128, 8'd128, 1'b0);   // 0x80 + 0x80
        apply_and_check(8'd255, 8'd0,   1'b1);   // 0xFF + 0 + Cin
        apply_and_check(8'd170, 8'd85,  1'b0);   // 0xAA + 0x55 = 0xFF
        apply_and_check(8'd1,   8'd255, 1'b0);   // Wrap around

        // Exhaustive sweep over a range
        for (i = 0; i < 256; i = i + 17) begin
            apply_and_check(i[7:0], ~i[7:0], 1'b0);
            apply_and_check(i[7:0],  i[7:0], 1'b1);
        end

        $display("=== Results: %0d PASSED | %0d FAILED ===", pass_count, fail_count);
        if (fail_count == 0)
            $display("ALL TESTS PASSED");
        else
            $display("SOME TESTS FAILED -- check log above");

        $finish;
    end

endmodule
```
## 5. Clock and Timing Setup for PYNQ-Z2
```
## 1. Define Dummy Clock (For Timing Analysis Only)
## Even if design is combinational, this enables timing engine
##create_clock -period 10.000 -name clk_dummy [get_ports clk_dummy]

## 2. Define Input/Output Delays (Optional but recommended for accuracy)
## Assumes data arrives 2ns after clock edge, must be stable 2ns before next edge
## set_input_delay -clock clk_dummy 2.0 [all_inputs]
##set_output_delay -clock clk_dummy 2.0 [all_outputs]

## 3. Tell Vivado these are false paths if you have no actual clock ports
## If your design has NO clock port at all, use set_max_delay instead:
set_max_delay -from [all_inputs] -to [all_outputs] 15.0

```
## 6. Optional: Mapping the Adder to PYNQ-Z2 LEDs, Switches, and Buttons
The following XDC file provides an example mapping for demonstrating part of the adder design on the PYNQ-Z2 board. Note that the onboard switches and push buttons are limited, so a full 8-bit hardware input demonstration requires additional I/O such as PMOD headers or AXI GPIO.
```
## ============================================================
## PYNQ-Z2 Constraints File (.xdc)
## For: 8-bit Adder Synthesis Demo
## Board: Digilent PYNQ-Z2 (Xilinx Zynq-7020 XC7Z020-1CLG400C)
##
## Mapping:
##   A[3:0]  → BTN0–BTN3  (on-board push buttons)
##   A[7:4]  → SW0–SW3    (slide switches)
##   B[3:0]  → SW4–SW7    (slide switches, repurposed)  ← change if needed
##   B[7:4]  → tied to 0 via XDC constant (see note below)
##   Cin     → BTN3 (or tie to GND for demo)
##   Sum[3:0]→ LED0–LED3
##   Cout    → LED4
##   Overflow→ LED5
##
## NOTE: PYNQ-Z2 has only 4 switches (SW0–SW3) and 4 push-buttons (BTN0–BTN3).
##       For a full 8-bit I/O demo, interface through AXI GPIO via PS/PL bridge,
##       or use the PMODA/PMODB headers as shown in the commented section below.
## ============================================================

# --- System Clock (125 MHz from PS) ---
set_property -dict { PACKAGE_PIN H16   IOSTANDARD LVCMOS33 } [get_ports { sys_clk }];
create_clock -add -name sys_clk_pin -period 8.00 -waveform {0 4} [get_ports { sys_clk }];

# --- Slide Switches ---
set_property -dict { PACKAGE_PIN M20   IOSTANDARD LVCMOS33 } [get_ports { A[0] }];  # SW0
set_property -dict { PACKAGE_PIN M19   IOSTANDARD LVCMOS33 } [get_ports { A[1] }];  # SW1
set_property -dict { PACKAGE_PIN N20   IOSTANDARD LVCMOS33 } [get_ports { A[2] }];  # SW2
set_property -dict { PACKAGE_PIN N19   IOSTANDARD LVCMOS33 } [get_ports { A[3] }];  # SW3

# --- Push Buttons ---
set_property -dict { PACKAGE_PIN D19   IOSTANDARD LVCMOS33 } [get_ports { B[0] }];  # BTN0
set_property -dict { PACKAGE_PIN D20   IOSTANDARD LVCMOS33 } [get_ports { B[1] }];  # BTN1
set_property -dict { PACKAGE_PIN L20   IOSTANDARD LVCMOS33 } [get_ports { B[2] }];  # BTN2
set_property -dict { PACKAGE_PIN L19   IOSTANDARD LVCMOS33 } [get_ports { Cin   }];  # BTN3

# --- LEDs ---
set_property -dict { PACKAGE_PIN R14   IOSTANDARD LVCMOS33 } [get_ports { Sum[0] }]; # LD0
set_property -dict { PACKAGE_PIN P14   IOSTANDARD LVCMOS33 } [get_ports { Sum[1] }]; # LD1
set_property -dict { PACKAGE_PIN N16   IOSTANDARD LVCMOS33 } [get_ports { Sum[2] }]; # LD2
set_property -dict { PACKAGE_PIN M14   IOSTANDARD LVCMOS33 } [get_ports { Sum[3] }]; # LD3
set_property -dict { PACKAGE_PIN P15   IOSTANDARD LVCMOS33 } [get_ports { Cout   }]; # LD4
set_property -dict { PACKAGE_PIN R16   IOSTANDARD LVCMOS33 } [get_ports { Overflow}];# LD5

# --- PMODA Header (for full 8-bit I/O) ---
# set_property -dict { PACKAGE_PIN Y18   IOSTANDARD LVCMOS33 } [get_ports { A[4] }];
# set_property -dict { PACKAGE_PIN Y19   IOSTANDARD LVCMOS33 } [get_ports { A[5] }];
# set_property -dict { PACKAGE_PIN Y16   IOSTANDARD LVCMOS33 } [get_ports { A[6] }];
# set_property -dict { PACKAGE_PIN Y17   IOSTANDARD LVCMOS33 } [get_ports { A[7] }];
# set_property -dict { PACKAGE_PIN U18   IOSTANDARD LVCMOS33 } [get_ports { B[4] }];
# set_property -dict { PACKAGE_PIN U19   IOSTANDARD LVCMOS33 } [get_ports { B[5] }];
# set_property -dict { PACKAGE_PIN W18   IOSTANDARD LVCMOS33 } [get_ports { B[6] }];
# set_property -dict { PACKAGE_PIN W19   IOSTANDARD LVCMOS33 } [get_ports { B[7] }];

# --- Timing Constraints ---
# All adder paths are combinational. False-path on outputs if registered externally.
set_false_path -from [get_ports {A[*] B[*] Cin}] -to [get_ports {Sum[*] Cout Overflow}]

```
## 7. Collecting LUT Usage and Critical Path Delay
After simulation is complete, follow these steps to collect area and timing results in Vivado:
1. Click **Run Synthesis**.
2. After synthesis is complete, click **Run Implementation**. The critical path delay is most accurate after implementation, placement, and routing.
3. Click **Open Synthesized Design** → **Report Utilization** to check logic resource usage.
  <img src="/pics/synthesis/synthesis1.png" width="200" />
</div>
<div align="center">
  <img src="/pics/synthesis/synthesis2.png" width="600" />
</div>
4. Click **Open Implemented Design** → **Report Timing Summary** to review timing performance.
<div align="center">
  <img src="/pics/synthesis/synthesis3.png" width="200" />
</div>

<div align="center">
  <img src="/pics/synthesis/synthesis4.png" width="600" />
</div>
Worst Negative Slack (WNS) indicates whether the design meets the timing requirement. If WNS is positive, timing is met. If WNS is negative, the design fails timing.
To inspect the maximum combinational delay, open **Other Path Groups** in the timing report.
<div align="center">
  <img src="/pics/synthesis/synthesis5.png" width="600" />
</div>

## 8. Reference Comparison Results
The following table shows reference results after synthesis and implementation. Actual results may vary depending on Vivado version, optimization settings, constraints, and device mapping.
| Adder Architecture | Area (LUT) | Critical Path (ns) |
|------|------------|-------------------|
|RCA   | 8          |14.526             |
|CLA   | 8          |14.571             |
|CSA   | 11         |13.617             |

## Discussion Questions
1. Which adder has the shortest critical path after implementation?
2. Which adder uses the fewest LUTs?
3. Why might the Carry Lookahead Adder not always outperform the Ripple Carry Adder on FPGA fabric?
4. How do FPGA carry-chain resources affect the timing results compared with theoretical gate-level analysis?




