# Individual Project: Embedded Systems Design on PYNQ-Z2
## Course, Platform, Timeline, and Workload
- Course: Embedded Systems Design (Zynq-7000 SoC).
- Hardware Platform: PYNQ-Z2 board.
- Timeline: 2–3 weeks.
- Group Size: Individual project.
- Estimated workload: 10–15 hours total, depending on project difficulty and prior tool familiarity.
  
| Phase | Estimated Time | Expected Output |
|---|---:|---|
| Proposal and design planning | 1–2 hours | Approved topic, scope, interfaces, and fallback plan. |
| RTL design and simulation | 3–5 hours | Custom Verilog module and passing testbench. |
| Vivado integration and bitstream | 3–5 hours | Block design, PS–PL interface, and generated bitstream. |
| Vitis/PYNQ verification | 2–3 hours | Software control and board-level verification evidence. |
| Final report and demo evidence | 2–3 hours | Final report, screenshots, results, and submission package. |
## 1. Project Objective
The objective of this project is to design, implement, and verify a practical embedded system using Verilog RTL in the programmable logic (PL) and software running on the Zynq processing system (PS). Each project must include at least one custom Verilog RTL module implemented in the PL and controlled or observed by software through PS–PL communication on the PYNQ-Z2 board.

## 2. Learning Outcomes
By completing this project, students should be able to:
- Define a practical embedded system use case.
- Design and simulate a custom Verilog RTL module.
- Integrate custom PL logic with the Zynq PS using AXI GPIO or AXI-Lite.
- Generate a Vivado bitstream for the PYNQ-Z2 board.
- Write a Vitis C application to configure, control, or observe the hardware.
- Verify hardware behavior using ILA, serial terminal output, LEDs, switches, PMOD signals, or board-level demonstration.
- Analyze resource utilization including LUTs, flip-flops, BRAM, DSP, and timing status.
- Document the design architecture, implementation process, verification results, and lessons learned.
## 3. Hardware and Software Requirements
- Board: PYNQ-Z2 (Zynq-7000 SoC).
- Design Tool: AMD Vivado 2025.2 or later.
- Software Tool: AMD Vitis for C-based verification applications.
- Language: Verilog RTL is required for the core hardware logic.
- Interface: AXI GPIO is the recommended default interface for PS–PL communication because it is simple and sufficient for most projects. Custom AXI-Lite may be used for advanced projects that require multiple configuration or status registers.
- Final hardware demonstration should use the PYNQ-Z2 board unless explicitly approved by the instructor.
- The final design should pass synthesis and implementation without critical warnings that prevent bitstream generation.
- Board: PYNQ-Z2 (Zynq-7000 SoC).
- Design Tool: AMD Vivado 2025.2 or later.
- Software Tool: AMD Vitis for C-based verification applications.
- Language: Verilog RTL is required for the core hardware logic.
- Interface: AXI GPIO is recommended for PS–PL communication; custom AXI-Lite may be used for advanced projects.
- Final hardware demonstration should use the PYNQ-Z2 board unless explicitly approved by the instructor.
- The final design should pass synthesis and implementation without critical warnings that prevent bitstream generation.
Note: Core logic must be implemented in Verilog RTL. Vitis HLS may be used only for comparison, reference, or optional extension work. HLS-generated IP cannot replace the required Verilog RTL implementation.
## 4. Minimum Viable Project
A minimum viable project must demonstrate one custom Verilog RTL module running in the programmable logic, controlled or observed by PS software, with simulation evidence, hardware evidence, and a short resource/timing analysis. A simple but complete working system is preferred over an ambitious project that cannot be demonstrated.
## 5. Project Topics and Scope
Students may choose one of the suggested topics below or propose their own topic. Any self-proposed topic must be approved by the instructor before implementation. Projects should be neither too trivial nor too ambitious. Basic projects are acceptable if they include clean RTL, PS–PL integration, simulation, and hardware verification. Intermediate projects are recommended for most students. Advanced projects should only be attempted if a minimal working baseline can be completed early.
Students may choose one of the suggested topics below or propose their own topic. Any self-proposed topic must be approved by the instructor before implementation. Projects should be neither too trivial nor too ambitious. A project that only reuses a previous lab without meaningful extension may receive reduced marks, and a project that cannot be demonstrated due to excessive complexity may also receive reduced marks.
### Suggested Topic Difficulty Guide
| Topic | Difficulty | Main Concepts |
|---|---|---|
| RTL PWM LED Driver | Basic | Counter, comparator, AXI control |
| Hardware Switch Debouncer | Basic | FSM, shift register, synchronization |
| Programmable Frequency Generator | Intermediate | Clock divider, configurable register, PMOD output |
| Hardware Event Counter | Intermediate | Edge detection, counter, AXI readback |
| Simple UART Transmitter or Receiver | Intermediate | Serial communication, timing, FSM |
| Reaction Timer Game | Intermediate | Timer, FSM, LED/button interface |
| Digital Stopwatch | Intermediate | Counter, start/stop/reset control, AXI readback |
| Simple Audio Tone Generator | Intermediate | Frequency generation, configurable output |
| LED Pattern Generator | Basic | Pattern control, speed control, AXI configuration |
| Mini Hardware Accelerator | Advanced | Vector sum, thresholding, moving average, or checksum |
### Use Case 01: RTL PWM LED Driver
- Baseline: PS writes a duty-cycle value; PL generates a PWM output for LED brightness control.
- Extension: Add multiple PWM channels, breathing-light mode, or configurable frequency.
- Smart Lighting: Control LED brightness via duty cycle instead of simple on/off blinking.
- Implement PWM logic in Verilog. Use AXI GPIO to set duty cycle from PS.

### Use Case 02: Hardware Switch Debouncer
- Baseline: PL filters noisy button input and sends a clean signal to PS.
- Extension: Add configurable debounce threshold or multi-button support.
- Industrial Input: Clean noisy button presses from PL pins before sending signals to PS.
- Implement FSM or shift-register debouncer in Verilog. Verify clean signals via C app.


### Use Case 03: Programmable Frequency Generator
- Baseline: PS writes a frequency selection value; PL outputs a configurable square wave on a PMOD pin.
- Extension: Add multiple output channels, duty-cycle control, or measured frequency readback.
- Signal Processing: Output a configurable frequency on a PMOD pin via Verilog clock divider.
- Use Verilog counters. Verify output frequency via Oscilloscope or ILA.

### Use Case 04: Hardware Event Counter
- Baseline: PL detects input edges and counts events; PS reads the count through AXI GPIO.
- Extension: Add reset, threshold interrupt, timestamping, or multiple counters.
- Data Acquisition: Count external events (e.g., button presses) and store count in a register.
- Implement Up-Counter in Verilog. PS reads count via AXI GPIO.

### Use Case 05: Simple UART Transmitter or Receiver
- Baseline: Implement a custom Verilog UART transmitter or receiver and verify serial communication timing.
- Extension: Add configurable baud rate, loopback mode, or transmit/receive status registers.
### Use Case 06: Reaction Timer Game
- Baseline: PL controls LEDs and measures the time between a start signal and button response; PS reads the measured reaction time.
- Extension: Add best-score tracking, random start delay, or multiple difficulty levels.
### Use Case 07: Digital Stopwatch
- Baseline: Implement start, stop, reset, and elapsed-time counting in PL; PS reads the current time value.
- Extension: Add lap time, countdown mode, or configurable time base.
### Use Case 08: Simple Audio Tone Generator
- Baseline: PL generates configurable square-wave tones selected by switches or PS commands.
- Extension: Add multiple notes, simple melody playback, or volume-style duty-cycle control.
### Use Case 09: LED Pattern Generator
- Baseline: PL generates programmable LED patterns; PS configures pattern mode and speed.
- Extension: Add user-defined patterns, random pattern mode, or pattern memory.
### Use Case 10: Mini Hardware Accelerator
- Baseline: Implement a simple hardware operation such as vector sum, thresholding, moving average, or checksum. PS writes input data and reads the computed result through AXI GPIO or AXI-Lite.
- Extension: Compare hardware execution with a software-only baseline, or add configurable data length.
## 6. Minimum Technical Requirements
Each project must include:
- At least one custom Verilog RTL module.
- At least one simulation testbench for the custom RTL module.
- A Vivado block design showing PS, AXI interconnect, and custom logic connection.
- Successful synthesis, implementation, and bitstream generation.
- A Vitis C application or equivalent software method to verify hardware behavior.
- At least one form of hardware evidence: ILA waveform, serial terminal output, LED behavior, PMOD signal measurement, or photo/video demonstration.
- A short resource and timing analysis using Vivado reports.
## 7. Proposal Checkpoint and Approval Criteria
By the end of the first project session, each student should submit a short proposal. A self-proposed topic should be approved only if it includes at least one custom Verilog RTL module, uses PS–PL communication, can be demonstrated on PYNQ-Z2, has a realistic 2–3 week scope, has clear inputs and outputs, includes verification evidence, and is not simply a direct copy of a previous lab.
Proposal template:

| Item | Student Response |
|---|---|
| Project title | |
| Use case/problem | |
| Input interface | |
| Output interface | |
| Custom RTL module | |
| PS–PL communication method | |
| Verification method | |
| Expected demo evidence | |
| Main risks | |
| Fallback plan | |

### 7.1 Source Code Package
- Verilog RTL source files.
- Verilog testbench files.
- Vivado project files or rebuild scripts.
- XDC constraint file.
- Vitis C application source code.
- Tcl automation scripts, if used.
### 7.2 Design Documentation
- System architecture diagram.
- Vivado block design screenshot.
- Data flow diagram between PS, AXI, and custom PL logic.
- State machine diagram, if FSM is used.
- Register map or AXI GPIO signal mapping.
### 7.3 Verification Evidence
- Simulation waveform screenshot.
- Hardware verification screenshot or photo.
- ILA waveform, serial terminal output, LED/PMOD measurement, or demonstration evidence.
Hardware evidence examples:

| Evidence Type | Suitable For |
|---|---|
| LED behavior | LED driver, pattern generator, reaction game. |
| Serial terminal output | Counter, stopwatch, accelerator result, status readback. |
| ILA waveform | Timing-sensitive designs or internal signal verification. |
| Oscilloscope or logic analyzer | Frequency generator, PWM, UART, or PMOD output. |
| Photo or video | Final board-level demonstration evidence. |
### 7.4 Evaluation Results
- Resource utilization table including LUTs, flip-flops, BRAM, DSP, and I/O usage.
- Timing summary result.
- Optional comparison with HLS or alternative implementation.


## 8. Acceptable Extensions
If students build on previous labs, the project must include a meaningful extension. Acceptable extensions include:
- Adding AXI-based configuration to a previous lab design.
- Adding hardware demonstration and PS control.
- Adding parameterization or multiple operating modes.
- Adding ILA-based verification.
- Comparing resource usage of two architectures.
- Adding performance timing, runtime comparison, or configurable operating modes.
## 9. Not Acceptable as an Individual Project
The following are not acceptable as final individual project submissions:
- Software-only project without custom PL hardware.
- Simulation-only project without board-level evidence.
- Direct copy of a previous lab exercise without meaningful extension.
- HLS-generated IP used as a replacement for the required Verilog RTL core logic.
- Reused external code without citation or explanation.
- Project that cannot generate a bitstream or demonstrate hardware behavior.
- Project with no clear PS–PL communication.
## 10. Academic Integrity
Students may refer to tutorials, open-source examples, and AI tools for learning support, debugging, or documentation improvement. However, all submitted code, diagrams, explanations, and demo materials must be understood by the student. Any reused source code, IP, tutorial, dataset, or AI-assisted content must be clearly acknowledged in the final report.
## 11. Hardware Safety
Do not connect external signals beyond the voltage limits of the PYNQ-Z2 board. External circuits, sensors, PMOD devices, or measurement equipment should be reviewed by the instructor before connection. Students are responsible for using the board carefully and returning it in functional condition.


