# Lab 3: Timing, Power Analysis, and FIFO Design
This lab focuses on FPGA design analysis and memory-based digital design. Students will compare different adder architectures using Vivado timing, power, and utilization reports, then implement and verify a synchronous FIFO using rotating read/write pointers.
## Learning Objectives
- Apply timing and power constraints in Vivado.
- Interpret timing, power, and utilization reports.
- Compare RCA, CLA, and CSA adder architectures.
- Understand WNS, clock period, and maximum operating frequency.
- Explain how FPGA primitives such as CARRY4 affect implementation results.
- Implement a synchronous FIFO using memory, read/write pointers, and status flags.
- Verify FIFO behavior using the provided testbench.
- Calculate minimum FIFO depth for different input/output data rates.
## Prerequisites
- Completion of Lab 1 and Lab 2.
- Basic understanding of Verilog combinational and sequential logic.
- Familiarity with Vivado synthesis and timing reports.
- Understanding of FSM-based adder design from Lab 2.
- Basic knowledge of counters, registers, and simple memory arrays.
# Section 1: FPGA Timing and Power Constraint Analysis (45–60 min)
We will use the Ripple Carry Adder as the baseline example. Please refer to the [RCA_FSM](/tutorials/Adder_FSM_timing_power.md).
Reference materials:
- Timing analysis: https://docs.amd.com/r/en-US/ug906-vivado-design-analysis/Timing-Analysis
- Power analysis: https://docs.amd.com/r/en-US/ug907-vivado-power-analysis-optimization/Analyzing-Power-in-the-Vivado-Integrated-Design-Environment
# Section 2: Adder Timing, Power Comparison, and FIFO Practice (180–240 min)
Download expected report and fill in the report [Timing Power Report](/tutorials/Lab3_FPGA_Lab_Adder_Timing_Power_report.docx) according to the following experiments.
In this section, students will compare three adder architectures:
- Ripple Carry Adder (RCA): simple structure, longer carry chain.
- Carry Lookahead Adder (CLA): faster carry computation, potentially higher logic usage.
- Carry Select Adder (CSA): parallel carry speculation, trade-off between speed and area.

For each architecture, students should record:
- Timing report results.
- Power report results.
- Utilization report results.
- WNS value.
- Estimated maximum operating frequency.
- Whether CARRY4 primitives are inferred.
Suggested report table:

| Architecture | LUT | FF | CARRY4 | WNS | Estimated Power | Timing Pass/Fail | Observation |
|---|---:|---:|---:|---:|---:|---|---|
| RCA | | | | | | | |
| CLA | | | | | | | |
| CSA | | | | | | | |

## 2.1 Carry Lookahead Adder and Carry Select Adder Practice
Using the RCA from Section 1 as a template, students will independently implement and synthesize the Carry Lookahead Adder (CLA) and Carry Select Adder (CSA). The FSM wrapper and XDC file remain unchanged; only the adder core module is replaced by changing the `ADDER_SEL` parameter.

### 2.1.1 CLA — Functional Requirements
Mandatory requirements:
- Module name: `cla_8bit`.
- Ports: `A[7:0]`, `B[7:0]`, `Cin`, `Sum[7:0]`, `Cout`, and `Overflow`.
- Compute Generate and Propagate signals: `G[i] = A[i] & B[i]`, `P[i] = A[i] ^ B[i]`.
- Compute carry values `C[1]` to `C[8]` using lookahead carry expansion.
- Compute `Sum[i] = P[i] ^ C[i]`.
- Assert `Cout = C[8]` and `Overflow = C[7] ^ C[8]`.
- Keep the module purely combinational.
Hint: the carry equation for `C[k]` uses the standard lookahead expansion:
`C[1] = G[0] | (P[0] & C[0])`
`C[2] = G[1] | (P[1] & G[0]) | (P[1] & P[0] & C[0])`
`C[k] = G[k-1] | (P[k-1] & G[k-2]) | ... | (P[k-1] & ... & P[0] & C[0])`
### 2.1.2 CSA — Functional Requirements
Mandatory requirements:
- Module name: `csa_8bit`.
- Ports: `A[7:0]`, `B[7:0]`, `Cin`, `Sum[7:0]`, `Cout`, and `Overflow`.
- Compute the lower 4-bit sum using the actual `Cin`.
- Pre-compute the upper 4-bit result twice: once with carry-in `0` and once with carry-in `1`.
- Select the correct upper result based on the lower half carry-out.
- Set signed overflow using: `Overflow = (A[7] == B[7]) && (Sum[7] != A[7]);`.
- Keep the module purely combinational.
### 2.1.3 Synthesis Instructions

For each adder (CLA, then CSA), follow these steps in order:

1. Add the new adder core `.v` file to the Vivado project.
2. In `fsm_adder_top.v`, change the parameter: `parameter ADDER_SEL = 1` (CLA) or `= 2` (CSA).
3. Re-run Synthesis (Vivado will detect the source change automatically). Use `-directive PerformanceOptimized` for all runs.
4. Open the Synthesized Design. Run **Report Timing Summary** (same settings as Part A).
5. Run **Report Power** (same activity settings: 25% toggle rate, 0.5 signal probability).
6. Run **Report Utilization** (Reports → Report Utilization).
7. Record all values in the Synthesis Results Table in Section 5.
8. Open the Synthesized Schematic and note whether CARRY4 primitives are inferred (or absent) for each adder. Record in the Observations column.

### 2.1.4 200 MHz Extension Challenge
Once all three adders are synthesized at 100 MHz, repeat all three synthesis runs with the clock constraint tightened to 200 MHz, where the clock period is 5.000 ns.

In the XDC file, change `create_clock -period 10.000 ...` to `create_clock -period 5.000 ...`.

Record the new WNS for each adder and determine:
- Which adder meets timing at 200 MHz without modification.
- Which adder first fails timing closure.
- The approximate maximum operating frequency for each adder.

If WNS is positive, estimate the critical path delay using:
`T_critical = T_clk - WNS`

Then estimate maximum frequency using:
`f_max ≈ 1 / T_critical`
---
## 2.2 Synchronous FIFO Design and Simulation
### 2.2.1 FIFO Concept
A FIFO uses memory, a write pointer, a read pointer, and a counter to manage data in first-in-first-out order. For this exercise, implement a synchronous FIFO with one clock, depth = 8, and data width = 8 bits.
<div align="center">
  <img src="/pics/lab3/1.png" width="800" />
</div>

<div align="center">
  <img src="/pics/lab3/2.png" width="800" />
</div>
### 2.2.2 Pre-Lab Question: FIFO Depth Calculation
An 8-bit FIFO receives data at 100 MHz and sends data out at 95 MHz. Each burst contains 4 Kbits of data. The interval between bursts is long enough for the FIFO to empty before the next burst starts. Calculate the minimum FIFO depth required in bytes.
Hint:
- Burst size = 4 Kbits = 4096 bits = 512 bytes.
- Input data rate is 100 MB/s if the FIFO writes one byte per clock.
- Output data rate is 95 MB/s if the FIFO reads one byte per clock.
- The FIFO must absorb the rate difference during the burst.
- Theoretical minimum depth is 26 bytes; in hardware, choose the next power-of-two depth, such as 32 bytes.

### 2.2.3 Top-Level Declaration
In this homework, students do not need to test the code on board. The testbench is provided. Students only need to implement the FIFO module and generate the expected waveform using the given testbench. Please use the entity declaration below:
```Verilog
module fifo(
	input clk,rst_n,
	input wr_en,rd_en,            //write enable signal and read enable signal
	input [7:0] buf_in,           // data input to be pushed to buffer
	output reg [7:0] buf_out,     // port to output the data using pop
	output empty, full,           // buffer empty and full indication 
	output reg [3:0] fifo_cnt  // number of data pushed in to buffer  
);
```
<div align="center">
  <img src="/pics/lab3/3.png" width="800" />
</div>
### 2.2.4 Functional Requirements
The FIFO must:
- Store up to 8 bytes of data.
- Use rotating read and write pointers.
- Assert `empty` when `fifo_cnt == 0`.
- Assert `full` when `fifo_cnt == 8`.
- Allow write only when `wr_en = 1` and the FIFO is not full.
- Allow read only when `rd_en = 1` and the FIFO is not empty.
- Increment `fifo_cnt` on write-only operation.
- Decrement `fifo_cnt` on read-only operation.
- Keep `fifo_cnt` unchanged when read and write happen at the same time.
- Wrap `rd_ptr` and `wr_ptr` automatically when reaching the end of memory.
### 2.2.5 Simulation Task
Using the provided testbench, generate the expected FIFO waveform. For example, when data is written, `fifo_cnt` should increase; when data is read, `fifo_cnt` should decrease. When the FIFO reaches 8 stored entries, `full` should be asserted. When the FIFO is empty, `empty` should be asserted. The testbench is given in:

```
`define BUF_WIDTH   4     // The buffer width is 3+1 bits.
module tb_fifo;
	reg clk,rst_n;
	reg wr_en,rd_en;
	reg [7:0] buf_in;		     	// data input to be pushed to buffer
	wire [7:0] buf_out;       		// port to output the data using pop.
	wire buf_empty,buf_full;  		// buffer empty and full indication 
	wire [`BUF_WIDTH-1:0] fifo_cnt;	// number of data pushed in to buffer 
	
	fifo dut(clk,rst_n,wr_en,rd_en,buf_in,buf_out,buf_empty,buf_full,fifo_cnt);
	
	always #10 clk = ~clk;
	
	initial begin
		clk = 0;
		rst_n = 0;
		wr_en = 0;
		rd_en = 0;
		buf_in = 0;
		#15;
		rst_n = 1;		
		push(1);
		fork
			push(2);
			pop();
		join			//push and pop together   
		push(10);
		push(20);
		push(30);
		push(40);
		push(50);
		push(60);
		push(70);
		pop();
		push(2);
		pop();
		pop();
		pop();
		pop();
		push(140);
		pop();
		push(50);//
		pop();
		pop();
		pop();
		pop();
		pop();
		push(140);
		pop();		
	end
	
	task push (input [7:0] data);
	begin
			buf_in = data;
			wr_en = 1;
			@(posedge clk);
			#5 wr_en = 0;
		end
	endtask
	
	task pop();
	begin
			rd_en = 1;
			@(posedge clk);
			#3 rd_en = 0;
	end
	endtask
endmodule
```


### 2.2.6 Verification Checklist
Students should verify:
- Reset behavior.
- First write operation.
- First read operation.
- FIFO count increment and decrement.
- Full flag assertion when 8 entries are stored.
- Empty flag assertion when all entries are read.
- No write is accepted when FIFO is full.
- No read is performed when FIFO is empty.
- Correct pointer wrap-around behavior.
# Section 3: Expected Deliverables (20–30 min)
# Section 4: Assessment Checklist
| Criteria | Expected Outcome |
|---|---|
| Timing analysis | Student correctly identifies WNS and timing status. |
| Power analysis | Student records and interprets power report results. |
| Utilization analysis | Student compares LUT, FF, and CARRY4 usage. |
| CLA implementation | Functional and purely combinational. |
| CSA implementation | Functional and purely combinational. |
| Architecture comparison | Student explains speed, area, and power trade-offs. |
| 200 MHz challenge | Student correctly evaluates timing closure. |
| FIFO depth calculation | Student calculates theoretical and practical FIFO depth. |
| FIFO implementation | Correct use of memory, read pointer, write pointer, and count. |
| FIFO flags | `empty` and `full` behave correctly. |
| FIFO simulation | Waveform matches the provided testbench. |
| Report quality | Results are clearly documented and explained. |
