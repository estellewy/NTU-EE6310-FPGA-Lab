# FPGA Design Laboratory
## Timing and Power Synthesis Optimisation
### Comparative Analysis of 8-Bit Adder Architectures

| RCA · Ripple Carry Adder | CLA · Carry Lookahead Adder | CSA · Carry Select Adder |
|:---:|:---:|:---:|

---

## Section 1 — Learning Outcomes

Upon successful completion of this two-hour laboratory session, students will have developed the following technical competencies:

| # | Learning Outcome | Measured By |
|---|---|---|
| **LO1** | **Static Timing Analysis (STA) Interpretation** | Reading and interpreting the Vivado Timing Summary Report: identifying Worst Negative Slack (WNS), Total Negative Slack (TNS), critical path origin/destination, and logic levels on the critical path for each adder architecture. |
| **LO2** | **Power Estimation and Activity-Based Analysis** | Configuring toggle-rate activity probabilities in the Vivado Power Report, distinguishing dynamic (switching) power from static (leakage) power, and correlating architectural choices with measured power figures. |
| **LO3** | **Resource Utilisation and Technology Mapping** | Interpreting the Vivado Utilisation Report to count LUTs, CARRY4 primitives, flip-flops, and I/O resources; explaining why each adder maps differently onto Zynq-7020 FPGA fabric. |
| **LO4** | **Design Space Trade-off Analysis** | Constructing a quantitative comparison of all three adder architectures across timing, power, and area dimensions; formulating and justifying an architecture recommendation for a given application constraint. |

---

## Section 2 — Pre-Lab Challenges

Before beginning the practical session, students should be familiar with the following theoretical trade-offs. The three design dimensions — area, speed, and power — are deeply interdependent on FPGA fabric, and no single architecture optimises all three simultaneously.

### 2.1 The Area – Speed – Power Triangle

| AREA (LUTs) | SPEED (Timing) | POWER (Switching) |
|---|---|---|
| The number of LUT6 cells, CARRY4 primitives, and flip-flops consumed. More parallelism requires more logic resources. | Determined by the critical path delay through the longest combinational chain. Measured as WNS at the target clock frequency. | Dynamic power scales with switching activity: **P = α · C · V² · f**. More nodes switching = higher power. |
| **RCA:** Fewest LUTs. Serial carry reuses the same logic conceptually. | **RCA:** Slowest. Carry ripples bit-by-bit — O(n) delay. | **RCA:** Lowest dynamic power. Fewest intermediate nodes. |
| **CLA:** Most LUTs. Each carry bit requires additional generate/propagate logic and carry-computation logic. | **CLA:** Theoretically fastest in generic gate-level logic because carries are computed in parallel — typically O(log n); however, on Xilinx FPGAs, RCA may perform competitively because Vivado can map the carry chain to dedicated CARRY4 primitives. | **CLA:** Highest. More generate/propagate nodes can toggle each cycle. |
| **CSA:** Moderate. Two half-adders plus a mux layer. | **CSA:** Balanced. One carry chain for lower half + mux. | **CSA:** Moderate. Two sub-adders but shorter switching chains. |

### 2.2 Pre-Lab Questions (Answer Before Attending)

Prepare written answers to the following questions. These will form the basis of the post-lab discussion.

1. For an N-bit RCA, derive the expression for the worst-case carry propagation delay in terms of the single full-adder carry delay `t_FA`. What is this expression for N = 8?

2. The Zynq-7020 LUT is 6-input. The CLA carry expression for bit 7 requires an 8-input function. How many LUT6 cells are needed to implement `C[8]` from its full Boolean expansion? Show your derivation.

3. Define Worst Negative Slack (WNS). If the clock period is 10 ns and the critical path delay is 7.3 ns, what is the WNS? Is timing met?

4. Dynamic power is `P_dyn = α · C · V² · f`. If all three adders operate at the same clock frequency and supply voltage, which parameter (α or C) accounts for the architectural power difference, and why?

5. Explain the purpose of the `set_false_path` XDC constraint. When is it appropriate to apply it to the output ports of a purely combinational adder module?

> **📌 FSM NOTE:** In this laboratory, the combinational adder modules are wrapped inside a simple three-state FSM (IDLE → COMPUTE → DONE). This wrapper serves two purposes: (1) it provides a registered input-capture stage so Vivado can apply realistic input-arrival constraints, and (2) it ensures that the `valid` output signal is asserted only after the combinational logic has settled, enabling accurate post-synthesis timing analysis. The FSM does not alter the adder logic; it acts as a testability scaffold.

---

## Section 3 — Part A: Guided Example — 8-Bit Ripple Carry Adder

This section provides a fully worked example using the RCA as the reference design. Each action is described step by step. Read this section carefully before proceeding to Part B.

### 3.1 Verilog Source Files

#### 3.1.1 Full Adder Cell (`full_adder.v`)

```verilog
// =============================================================
// full_adder.v  —  1-bit Full Adder Cell
// Target : Xilinx Zynq-7020 (PYNQ-Z2)
// =============================================================
`timescale 1ns / 1ps

module full_adder (
    input  wire  a,
    input  wire  b,
    input  wire  cin,
    output wire  sum,
    output wire  cout
);
    assign sum  = a ^ b ^ cin;
    assign cout = (a & b) | (b & cin) | (a & cin);
endmodule
```

#### 3.1.2 8-Bit RCA Core (`rca_8bit.v`)

```verilog
// =============================================================
// rca_8bit.v  —  8-bit Ripple Carry Adder
// Structural implementation: 8 full_adder cells in series.
// Carry propagates serially — O(n) critical path.
// =============================================================
`timescale 1ns / 1ps

module rca_8bit (
    input  wire [7:0] A,
    input  wire [7:0] B,
    input  wire       Cin,
    output wire [7:0] Sum,
    output wire       Cout,
    output wire       Overflow   // Signed overflow: C[6]^C[7]
);
    wire [8:0] c;   // c[0] = Cin, c[8] = Cout
    assign c[0] = Cin;

    genvar i;
    generate
        for (i = 0; i < 8; i = i + 1) begin : FA_CHAIN
            full_adder fa_inst (
                .a(A[i]), .b(B[i]), .cin(c[i]),
                .sum(Sum[i]), .cout(c[i+1])
            );
        end
    endgenerate

    assign Cout     = c[8];
    assign Overflow = c[7] ^ c[8];  // V = Cin[MSB] XOR Cout[MSB]
endmodule
```

#### 3.1.3 FSM Wrapper (`fsm_adder_top.v`) — Parameterised for All Three Adders

```verilog
// =============================================================
// fsm_adder_top.v  —  FSM Wrapper for 8-bit Adder Modules
// Parameter ADDER_SEL selects the adder core at synthesis time.
//   0 = RCA (Ripple Carry)     <- Part A default
//   1 = CLA (Carry Lookahead)  <- Part B
//   2 = CSA (Carry Select)     <- Part B
// FSM States: IDLE -> COMPUTE -> DONE
// =============================================================
`timescale 1ns / 1ps

module fsm_adder_top #(
    parameter ADDER_SEL = 0   // 0=RCA, 1=CLA, 2=CSA
)(
    input  wire        clk,
    input  wire        rst_n,  // Active-low synchronous reset
    input  wire        start,  // Pulse to begin
    input  wire [7:0]  A,
    input  wire [7:0]  B,
    input  wire        Cin,
    output reg  [7:0]  Sum,
    output reg         Cout,
    output reg         Overflow,
    output reg         valid,  // Result is stable
    output reg  [1:0]  state_dbg
);
    // FSM state encoding
    localparam IDLE    = 2'b00;
    localparam COMPUTE = 2'b01;
    localparam DONE    = 2'b10;

    reg [1:0]  state;
    reg [7:0]  A_r, B_r;
    reg        Cin_r;

    // Combinational adder outputs (wires from selected core)
    wire [7:0] sum_w;
    wire       cout_w, ovf_w;

    // ---- Adder core instantiation (generate select) ----
    generate
        if (ADDER_SEL == 0) begin : G_RCA
            rca_8bit core (.A(A_r),.B(B_r),.Cin(Cin_r),
                           .Sum(sum_w),.Cout(cout_w),.Overflow(ovf_w));
        end else if (ADDER_SEL == 1) begin : G_CLA
            cla_8bit core (.A(A_r),.B(B_r),.Cin(Cin_r),
                           .Sum(sum_w),.Cout(cout_w),.Overflow(ovf_w));
        end else begin : G_CSA
            csa_8bit core (.A(A_r),.B(B_r),.Cin(Cin_r),
                           .Sum(sum_w),.Cout(cout_w),.Overflow(ovf_w));
        end
    endgenerate

    // ---- FSM ----
    always @(posedge clk) begin
        if (!rst_n) begin
            state <= IDLE; valid <= 0; state_dbg <= IDLE;
            Sum <= 0; Cout <= 0; Overflow <= 0;
        end else begin
            state_dbg <= state;
            case (state)
                IDLE: begin
                    valid <= 0;
                    if (start) begin
                        A_r <= A; B_r <= B; Cin_r <= Cin;
                        state <= COMPUTE;
                    end
                end
                COMPUTE: begin
                    // Combinational adder has settled; register outputs
                    Sum      <= sum_w;
                    Cout     <= cout_w;
                    Overflow <= ovf_w;
                    state    <= DONE;
                end
                DONE: begin
                    valid <= 1;
                    if (start) state <= IDLE; // Accept next operands
                end
                default: state <= IDLE;
            endcase
        end
    end
endmodule
```

---

### 3.2 Vivado Project Setup — Step-by-Step

#### Step 1 — Create a Project 

Launch Vivado 2025.x. Select **File → Project → New**.

- **Project Name:** `adder_lab`   **Location:** `~/fpga_lab/adder_lab`
- **Project Type:** RTL Project. Do not select the no-sources option.
- Click **Next** through **Add Sources**. You will add files in the next step.

#### Step 2 — Add Source Files

In Flow Navigator, click **Add Sources → Add or Create Design Sources**.

- Add: `full_adder.v`, `rca_8bit.v`, `fsm_adder_top.v`
- For Part B, also add: `cla_8bit.v`, `csa_8bit.v`
- Set top module: right-click `fsm_adder_top` in Sources panel → **Set as Top**
- Verify hierarchy: `fsm_adder_top` → `rca_8bit` → `full_adder` (×8)

#### Step 3 — Create Constraints File (XDC) 

In Flow Navigator, click **Add Sources → Add or Create Constraints**. Create `pynqz2_adder.xdc` and paste the following content:

```tcl
## =============================================================
## pynqz2_adder.xdc  —  Constraints for PYNQ-Z2 (XC7Z020-1CLG400C)
## Clock: 100 MHz  (period = 10.000 ns)
## =============================================================

# --- Primary Clock (125 MHz on-board, constrained to 100 MHz) ---
set_property -dict { PACKAGE_PIN H16 IOSTANDARD LVCMOS33 } [get_ports { clk }]
create_clock -add -name sys_clk -period 10.000 -waveform {0 5} [get_ports { clk }]

# --- Reset (active-low) ---
set_property -dict { PACKAGE_PIN D19 IOSTANDARD LVCMOS33 } [get_ports { rst_n }]

# --- Start pulse ---
set_property -dict { PACKAGE_PIN D20 IOSTANDARD LVCMOS33 } [get_ports { start }]

# --- Operand A: SW0–SW3 (lower nibble) ---
set_property -dict { PACKAGE_PIN M20 IOSTANDARD LVCMOS33 } [get_ports { A[0] }]
set_property -dict { PACKAGE_PIN M19 IOSTANDARD LVCMOS33 } [get_ports { A[1] }]
set_property -dict { PACKAGE_PIN N20 IOSTANDARD LVCMOS33 } [get_ports { A[2] }]
set_property -dict { PACKAGE_PIN N19 IOSTANDARD LVCMOS33 } [get_ports { A[3] }]
# A[7:4] and B[7:0] routed via PMODA/B headers (see full XDC)

# --- Carry-in ---
set_property -dict { PACKAGE_PIN L20 IOSTANDARD LVCMOS33 } [get_ports { Cin }]

# --- Outputs: Sum[3:0] -> LED0-LED3, Cout -> LED4, Overflow -> LED5 ---
set_property -dict { PACKAGE_PIN R14 IOSTANDARD LVCMOS33 } [get_ports { Sum[0] }]
set_property -dict { PACKAGE_PIN P14 IOSTANDARD LVCMOS33 } [get_ports { Sum[1] }]
set_property -dict { PACKAGE_PIN N16 IOSTANDARD LVCMOS33 } [get_ports { Sum[2] }]
set_property -dict { PACKAGE_PIN M14 IOSTANDARD LVCMOS33 } [get_ports { Sum[3] }]
set_property -dict { PACKAGE_PIN P15 IOSTANDARD LVCMOS33 } [get_ports { Cout     }]
set_property -dict { PACKAGE_PIN R16 IOSTANDARD LVCMOS33 } [get_ports { Overflow }]
set_property -dict { PACKAGE_PIN N15 IOSTANDARD LVCMOS33 } [get_ports { valid    }]

# --- Timing: input arrival and output required times ---
set_input_delay  -clock sys_clk -max 2.0 [get_ports {A[*] B[*] Cin start}]
set_input_delay  -clock sys_clk -min 0.5 [get_ports {A[*] B[*] Cin start}]
set_output_delay -clock sys_clk -max 2.0 [get_ports {Sum[*] Cout Overflow valid}]
set_output_delay -clock sys_clk -min 0.5 [get_ports {Sum[*] Cout Overflow valid}]
```

#### Step 4 — Run Synthesis 

In Flow Navigator, click **Run Synthesis**. In the Launch Runs dialog:

- **Strategy:** Use **PerformanceOptimized** for all three adder runs to ensure a consistent comparison.
- **Enable:** `-flatten_hierarchy rebuilt` (preserves hierarchy in reports)
- When prompted: **Open Synthesized Design → OK**

---

### 3.3 Generating and Interpreting the Timing Summary Report

#### 3.3.1 Generate the Report

With the Synthesized Design open, navigate to: **Reports → Timing → Report Timing Summary**
In the dialog, ensure the following settings are selected:
- Path delay type: `max` (setup check)
- Max paths: `10` (sufficient for lab analysis)
- Click **OK**. The report opens in the Timing Results panel.

#### 3.3.2 Key Fields to Record

| Field | Location in Report | Interpretation |
|---|---|---|
| **WNS (Worst Neg. Slack)** | Design Timing Summary | Positive = timing met. Negative = violation. Target: ≥ 0.000 ns at 100 MHz. |
| **TNS (Total Neg. Slack)** | Design Timing Summary | Sum of all negative slacks. 0.000 = all paths pass. Large negative = severe violations. |
| **Failing Endpoints** | Design Timing Summary | Number of paths that violate the clock constraint. Target: 0. |
| **Critical Path Delay** | Path 1 (worst path) | Data path delay + logic levels. Identifies the bottleneck gate. |
| **Logic Levels** | Path 1 details | Number of logic stages on the critical path. More levels = slower. |
| **Start/End Point** | Path 1 details | Identifies which register/port starts and ends the critical path. |

> **🔍 OBSERVE:** For the RCA at 100 MHz, Vivado may infer CARRY4 primitives for the carry chain. Open the Synthesized Schematic (**Open Synthesized Design → Schematic**) and confirm whether the carry chain maps to CARRY4 cells or LUT6 fabric. CARRY4 primitives operate significantly faster than equivalent LUT logic and may allow the RCA to meet timing at 100 MHz despite its serial carry structure. Record your observation.

---

### 3.4 Generating and Interpreting the Power Estimation Report

#### 3.4.1 Configure Activity Probabilities (Critical for Accuracy)

Power-estimation accuracy depends on the signal activity probabilities provided to Vivado. By default, Vivado uses a 12.5% toggle rate and 0.5 signal probability. For realistic adder analysis:

- Navigate to: **Reports → Report Power**
- In the dialog, click the **Activity** tab.
- Set **Default Toggle Rate:** `25%` (reflects typical arithmetic data patterns)
- Set **Signal Probability:** `0.5` (balanced high/low distribution)
- These values apply globally; individual signals can be overridden in the XDC:

```tcl
# Set activity on specific input ports in the XDC
set_switching_activity -toggle_rate 25 -static_probability 0.5 [get_ports {A[*]}]
set_switching_activity -toggle_rate 25 -static_probability 0.5 [get_ports {B[*]}]
set_switching_activity -toggle_rate 12 -static_probability 0.5 [get_ports {Cin}]
```

#### 3.4.2 Key Power Report Fields

| Power Component | Meaning and What to Record |
|---|---|
| **Total On-Chip Power (mW)** | Sum of all power components. Primary comparison metric. Record for each adder. |
| **Dynamic Power (mW)** | Power from logic switching: P = α C V² f. Scales with toggle rate setting. Sub-divided into Logic, Signals, I/O, and Clock. |
| **Logic Power (mW)** | Power consumed by the LUT and carry-chain cells specifically. Directly reflects adder complexity. |
| **Static Power (mW)** | Leakage power. Approximately constant for same device and temperature. Should be nearly identical across all three adders. |
| **Confidence Level** | Vivado's self-assessed accuracy: Low / Medium / High. Low confidence indicates insufficient activity constraints. |

> **⚠️ IMPORTANT:** The Confidence Level must be **Medium or High** for valid power comparisons. If it shows Low, return to the Report Power dialog and verify that activity constraints have been applied. A Low-confidence result with default activity settings may underestimate dynamic power and produce misleading comparisons between the three adder architectures.

---



## Section 4 — Technical Constraints & Quick Reference

### 4.1 Mandatory Synthesis Constraints Summary

| Parameter | Required Value / Setting |
|---|---|
| **Target Part** | `xc7z020clg400-1` (Xilinx Zynq-7020, speed grade -1) |
| **Clock Period** | `10.000 ns` (100 MHz) for baseline; `5.000 ns` (200 MHz) for extension |
| **Synthesis Directive** | `PerformanceOptimized` (all three adder runs) |
| **Flatten Hierarchy** | `-flatten_hierarchy rebuilt` (preserves module boundaries in reports) |
| **FSM Extraction** | One-hot encoding (set via: `-fsm_extraction one_hot`) |
| **Toggle Rate** | `25%` (set in Report Power dialog or via XDC `set_switching_activity`) |
| **Signal Probability** | `0.5` (balanced activity; set alongside toggle rate) |
| **Max Paths (Timing)** | `10` paths (sufficient for critical path identification) |
| **ADDER_SEL Parameter** | `0` = RCA, `1` = CLA, `2` = CSA (change in `fsm_adder_top.v`) |

---

### 4.2 Vivado Report Navigation Quick Reference

| Report | Menu Path | Key Section to Read |
|---|---|---|
| **Timing Summary** | Reports → Timing → Report Timing Summary | Design Timing Summary tab; Path 1 (worst path) |
| **Utilisation** | Reports → Report Utilization | Slice Logic: LUTs, FFs, CARRY4 |
| **Power** | Reports → Report Power | Summary tab; On-Chip Power breakdown |
| **Schematic** | Open Synthesized Design → Schematic | Carry chain: look for CARRY4 cells |
| **Clock Networks** | Reports → Clock Networks | Confirm single clock domain |
| **Datasheet** | Tools → Timing → Report Datasheet | All path delay values (post-impl) |

---

### 4.3 Glossary of Key Terms

| Term | Definition |
|---|---|
| **WNS** | Worst Negative Slack. The timing margin on the most critical path. WNS ≥ 0 means timing is met; negative WNS indicates a violation. |
| **TNS** | Total Negative Slack. The algebraic sum of all negative slacks across all failing paths. A value of 0 means all paths pass. |
| **Critical Path** | The combinational path with the longest delay, which limits the maximum operating frequency of the design. |
| **CARRY4** | Xilinx-specific fast carry-chain primitive on Zynq-7000 fabric. Operates faster than equivalent LUT-based carry logic. |
| **LUT6** | 6-input Look-Up Table. The fundamental logic cell on Zynq-7020 FPGA fabric. Can implement any Boolean function of up to 6 inputs. |
| **Dynamic Power** | Power consumed by switching activity. Proportional to toggle rate, capacitance, supply voltage squared, and clock frequency. |
| **Static Power** | Leakage current power, independent of switching activity. Approximately constant for a given device at a given temperature. |
| **Toggle Rate** | The fraction of clock cycles in which a signal changes value. Used by Vivado to estimate dynamic power. |
| **Signal Probability** | The fraction of time a signal is logic high. Combined with toggle rate to model switching activity in power analysis. |
| **false_path** | An XDC timing exception that instructs Vivado to ignore a particular path in Static Timing Analysis. |
| **f_max** | Maximum operating frequency. Estimated from the critical path delay as `f_max ≈ 1 / (T_clk − WNS)` when WNS is reported against a known constrained clock period. |
| **FSM** | Finite State Machine. In this lab, a 3-state wrapper (IDLE → COMPUTE → DONE) that controls input registration and output validation. |

---



