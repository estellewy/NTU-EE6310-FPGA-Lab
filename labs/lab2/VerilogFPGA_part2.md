# Lab 2: FSM Design, Synthesis, and FPGA Validation
This lab focuses on FSM-based digital system design, synthesis analysis, FPGA constraints, and hardware validation using Vivado and the PYNQ-Z2 board. Students will learn how design choices affect implementation results such as LUT usage, timing, and control logic complexity.
## Learning Objectives
- Understand the FPGA synthesis flow in Vivado.
- Apply basic timing and area constraints.
- Compare FPGA resource usage for different adder architectures.
- Design a finite state machine (FSM) with clear states and transitions.
- Integrate FSM control logic with datapath modules.
- Handle button inputs safely using synchronization or debouncing.
- Verify designs through simulation before FPGA deployment.
- Analyze synthesis and implementation reports.
## Prerequisites
- Completion of Lab 1 or equivalent knowledge of basic Verilog and Vivado simulation.
- Familiarity with combinational logic, registers, and simple testbenches.
- Vivado installed and configured for the target FPGA board.
- PYNQ-Z2 board available if hardware demonstration is required.
# Section 1: Basic Synthesis and Area Constraint Verification (45–60 min)
FPGA board synthesis refers to [Adder Synthesis](/tutorials/adder_synthesis.md). Use this exercise to verify the area constraint and practise reading synthesis reports.
In this section, students should:
1. Open or create the adder synthesis project in Vivado.
2. Run synthesis for the provided adder design.
3. Review the synthesis report.
4. Record LUT, FF, and I/O resource usage.
5. Apply or review the area constraint.
6. Compare the synthesized result against the expected area constraint.
# Section 2: FSM-Based Adder Controller (90–120 min)
## 2.1 Description
Design and implement an FSM-based adder system. The FSM controls when operands are loaded, when computation starts, and when the output result becomes valid. The design should clearly separate the controller FSM from the adder datapath.
Suggested FSM states:
| State | Description |
|-------|-------------|
| IDLE | Wait for `start` signal. |
| LOAD | Capture input operands. |
| COMPUTE | Perform adder operation or wait for configured delay. |
| DONE | Assert `valid` when the result is stable. |
| ERROR | Optional state for overflow or unexpected condition. |
Suggested transitions:
- `IDLE → LOAD` when `start = 1`.
- `LOAD → COMPUTE` after operands are registered.
- `COMPUTE → DONE` when computation is complete.
- `DONE → IDLE` when the operation is acknowledged.
- `DONE → LOAD` if a new `start` arrives for back-to-back operation.
- Any state may transition to `ERROR` if an invalid condition is detected.

```
start
IDLE ──────► LOAD ──► COMPUTE/STAGES ──► DONE
  ▲                                       │
  └───────────── start (new op) ──────────┘
  ERROR ◄── (unexpected carry / overflow)
```
## 2.2 Task Breakdown
### Mandatory Task: FSM-Based RCA Adder
- Implement an 8-bit Ripple Carry Adder (RCA).
- Create a 3-state or 4-state FSM using binary or one-hot encoding.
- Generate `busy`, `valid`, and optional `done` signals.
- Connect the FSM controller to input/output registers and the adder datapath.
- Run synthesis and implementation in Vivado.
- Record total LUT usage, FF usage, I/O usage, and critical path delay.

### Optional Extension: Additional Adder Architectures
- Implement CLA and CSA only if time allows.
- Compare implementation results with the RCA baseline.
- Leave detailed timing and power comparison to Lab 3.

### Hardware Validation
- Map `start` to a push button.
- Map `valid` or `done` to an LED.
- Program the PYNQ-Z2 board and confirm correct operation if hardware testing is required.
### Stage 1: Datapath Design
- Implement an 8-bit Ripple Carry Adder (RCA).
- Optional: implement Carry Lookahead Adder (CLA) and Carry Save Adder (CSA) for comparison.

### Stage 2: FSM Controller Design
- Create a 3-state or 4-state FSM using binary or one-hot encoding.
- Generate `busy`, `valid`, and optional `done` signals.

### Stage 3: Integration
- Connect the FSM controller to input and output registers.
- Connect the controller to the selected adder datapath.
- Use registers to store input operands and output results.

### Stage 4: Synthesis and Implementation Analysis
- Run synthesis and implementation in Vivado.
- Record total LUT usage, FF usage, I/O usage, and critical path delay.
- Compare implementation results for different adder architectures if extension tasks are completed.

### Stage 5: Hardware Validation
- Map `start` to a push button.
- Map `valid` or `done` to an LED.
- Program the PYNQ-Z2 board and confirm correct operation.
## 2.3 Control Signal Definition
| Signal | Direction | Description |
|--------|-----------|-------------|
| `start` | Input | Triggers a new adder operation. |
| `busy` | Output | High while the FSM is processing an operation. |
| `valid` | Output | Pulses high when the result is stable. |
| `done` | Output | Optional signal indicating operation completion. |
| `error` | Output | Optional signal for overflow or invalid condition. |
## 2.4 Testbench Requirements
The FSM-based adder testbench should verify:
- Reset behavior.
- Single addition operation.
- Back-to-back operations.
- `busy` assertion during computation.
- `valid` pulse when the result is stable.
- Correct result for several input pairs.
- Optional overflow or error behavior.
Suggested test cases:
| A | B | Expected Result |
|---:|---:|----------------:|
| 3 | 5 | 8 |
| 15 | 1 | 16 |
| 127 | 1 | 128 |
| 255 | 1 | 0 or overflow, depending on design choice |
## 2.5 Challenges
- Timing closure if the combinational delay exceeds the clock period.
- FSM overhead from additional control logic.
- State encoding trade-offs between one-hot and binary encoding.
- Input/output synchronization for asynchronous push-button inputs.
- Resource usage if multiple adder architectures are implemented in one design.
# Section 3: Traffic Light Controller (60–90 min)
## 3.1 Description
Design and implement a traffic light controller that manages three LED outputs representing Red (`R`), Yellow (`Y`), and Green (`G`) lights. The controller should use timed state transitions to simulate real-world traffic behavior and support a pedestrian button input.
## 3.2 Suggested FSM State Definition
| State | Red | Yellow | Green | Duration | Description |
|-------|----:|-------:|------:|---------:|-------------|
| GREEN | 0 | 0 | 1 | 5 s | Normal traffic flow. |
| YELLOW | 0 | 1 | 0 | 2 s | Warning before stop. |
| RED | 1 | 0 | 0 | 5 s | Stop traffic. |
| PED_WAIT | 1 | 0 | 0 | 3 s | Pedestrian crossing interval. |
For simulation, students may use smaller counter values instead of real-time seconds.
## 3.3 Pedestrian Button Requirement
- The pedestrian button should be synchronized to the system clock.
- A pedestrian request should be latched when the button is pressed.
- The request should not immediately interrupt the GREEN state.
- The controller should complete GREEN and YELLOW before entering the pedestrian crossing state.
- After the pedestrian crossing interval, the request flag should be cleared.
- The FSM should return to the normal traffic sequence.
## 3.4 Button Input Handling
Because push buttons are asynchronous to the FPGA clock, students should add:
- A two-flip-flop synchronizer to reduce metastability risk.
- Optional debounce logic to avoid multiple triggers from one physical button press.
## 3.5 Testbench Requirements
The traffic light controller testbench should verify:
- Reset state.
- Normal `GREEN → YELLOW → RED → GREEN` sequence.
- Correct duration of each state.
- Pedestrian request capture.
- Pedestrian crossing state entry after a safe transition.
- No conflicting LED outputs, such as Red and Green ON at the same time.
## 3.6 Challenges
- Design and manage a multi-state FSM with clear and maintainable state definitions.
- Implement accurate timing control using counters or clock division techniques.
- Handle asynchronous pedestrian button input safely.
- Prioritize pedestrian requests without breaking normal traffic flow.
- Ensure safe transitions that prevent conflicting signals.
- Verify correct operation through simulation before hardware deployment.
# Section 4: Expected Deliverables (15–20 min)
Students should submit:
- Verilog source code for the FSM-based adder controller.
- Verilog source code for the selected adder datapath.
- Verilog source code for the traffic light controller.
- Testbench files for both designs.
- Simulation waveform screenshots.
- Vivado synthesis report screenshots.
- Resource utilization summary: LUTs, FFs, I/O, and critical path delay.
- Constraint file `.xdc` used for FPGA board testing.
- Optional: short hardware demonstration video or photo.
# Section 5: Assessment Checklist
| Criteria | Expected Outcome |
|---------|------------------|
| Synthesis flow | Student can run synthesis and read the report. |
| Area analysis | LUT and FF usage are recorded correctly. |
| FSM design | States and transitions are clearly defined. |
| FSM coding style | Sequential and combinational logic are clearly separated. |
| Adder integration | FSM correctly controls datapath inputs and outputs. |
| Control signals | `busy`, `valid`, and `start` behave correctly. |
| Button handling | Pedestrian or start button is synchronized and optionally debounced. |
| Traffic light logic | LED sequence follows required timing. |
| Safety behavior | No conflicting traffic light outputs occur. |
| Verification | Testbench covers reset, normal operation, and edge cases. |
| FPGA validation | Design works on the PYNQ-Z2 board if hardware testing is required. |

