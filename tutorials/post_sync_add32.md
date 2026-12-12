

# FPGA Post-Synthesis Lab
## 32-bit VHDL Carry Lookahead Adder on PYNQ-Z2 (Vivado 2025.2, No Python)
**Tool flow:** Vivado 2025.2 with RTL simulation, synthesis, and post-synthesis simulation. This lab does not require Python or PYNQ runtime execution.
## Overview of Carry Lookahead Adder Design

The carry lookahead adder (CLA) reduces carry propagation delay by computing generate and propagate signals in parallel. This lab uses a hierarchical design that builds a 32-bit adder from smaller CLA blocks.
Carry lookahead adder with 4-bit structure:
  <img src="/pics/lab6/CLA4.jpg" width="500" />
Carry lookahead adder with 32-bit structure:
  <img src="/pics/lab6/CLA32.png" width="500" />

## 1) Objectives

- Create a Vivado RTL project targeting the PYNQ-Z2 board or equivalent Zynq-7020 device.
- Implement and organize a synthesizable 32-bit carry lookahead adder in VHDL.
- Verify the design using a self-checking testbench with directed and random test cases.
- Run behavioral simulation, synthesis, and post-synthesis functional simulation.
- Analyze correctness, resource utilization, timing, and benchmark results.

## 2) Prerequisites

### Software
- Vivado 2025.2 (with XSIM)
- (Optional) Digilent board files for PYNQ-Z2

### Hardware
- PYNQ-Z2 board
- USB cable (JTAG)

### Files to Create
- `add32.vhd`
- `pack_cla.vhd`
- `cla.vhd`
- (Optional) `add32_wrapper.vhd`
- `post_synth_add32.xdc`

---

## 3) Create Project

1. Open Vivado → **Create Project**  
2. Name: `post_sync_adder32`  
3. Type: **RTL Project**  
4. Choose board **PYNQ-Z2** (or matching Zynq-7020 part)

---

## 4) Add RTL Source Code

### Pre-lab Questions
1. What are the primary distinctions between VHDL and Verilog in the context of FPGA design?
2. What are the advantages of using a modular or hierarchical approach when designing circuits such as a 32-bit carry lookahead adder?

### RTL Files
`add32.vhd`

```vhdl
Library IEEE;
use IEEE.std_logic_1164.all;

use WORK.LOCAL.ALL;

entity add32 is
	port(clk : in std_logic;
	 reset: in std_logic;
	 a : in std_logic_vector(31 downto 0);
	 b : in std_logic_vector(31 downto 0);
	 cin : in std_logic;
	 m: in std_logic;
	 s : out std_logic_vector(31 downto 0);
	 overflow: out std_logic;
	 cout :	inout std_logic);
end add32;

--}} End of automatically maintained section

architecture add32 of add32 is	 
signal tempa : std_logic_vector(31 downto 0);
signal tempb : std_logic_vector(31 downto 0);
signal temps : std_logic_vector(31 downto 0); 

component ADDER 
      port(
           a       :in std_logic_vector(31 downto 0);
           b       :in std_logic_vector(31 downto 0);
           s       :out std_logic_vector(31 downto 0);      
           cin     :in std_logic;
           cout    :inout std_logic; 
           overflow :out std_logic;
		   m       :in std_logic
           );
end component;    


begin
  process(clk, reset)
    begin
	  if reset='1' then
		  tempa<=(others=>'0');
		  tempb<=(others=>'0');
	  elsif clk'event and clk='1' then
		  tempa<=a;
		  tempb<=b;
	  end if;
  end process;	
  
  U1: ADDER port map ( 
             tempa,
      	  	 tempb,
      		 temps,
      		 cin,
      		 cout,
      		 overflow,
			 m);

  
  process(clk, reset) 
  begin
  if reset='1' then
	  s<=(others =>'0');
  elsif clk'event and clk='1' then
	  s<=temps;
  end if;
  end process;
end add32;

```
`cla.vhd`
```vhdl
Library IEEE;
use IEEE.std_logic_1164.all;

use WORK.LOCAL.ALL;

---------------------------------
-- A 32-bit carry-lookahead adder
---------------------------------

entity ADDER is
  port(A, B: in STD_LOGIC_VECTOR(31 downto 0);
       CIN: in STD_LOGIC;
       S: out STD_LOGIC_VECTOR(31 downto 0);
       COUT: inout STD_LOGIC;
	   OVERFLOW  :out std_logic;
	   m:in std_logic);
end ADDER;

architecture BEHAVIOR of ADDER is

  signal GG,GP,GC: STD_LOGIC_VECTOR(7 downto 0);
    -- First-level generate, propagate, carry
  signal GGG, GGP, GGC: STD_LOGIC_VECTOR(3 downto 0);
    -- Second-level gen, prop, carry
  signal GGGG, GGGP: STD_LOGIC;
  -- Third-level gen, prop 
  signal C30 :std_logic;

begin
  -- Compute Sum and 1st-level Generate and Propagate
  -- Use input data and the 1st-level Carries computed
  -- later.
  BITSLICE(A( 3 downto  0),B( 3 downto  0),GC(0),
           S( 3 downto  0),GP(0), GG(0),m);
  BITSLICE(A( 7 downto  4),B( 7 downto  4),GC(1),
           S( 7 downto  4),GP(1), GG(1),m);
  BITSLICE(A(11 downto  8),B(11 downto  8),GC(2),
           S(11 downto  8),GP(2), GG(2),m);
  BITSLICE(A(15 downto 12),B(15 downto 12),GC(3),
           S(15 downto 12),GP(3), GG(3),m);
  BITSLICE(A(19 downto 16),B(19 downto 16),GC(4),
           S(19 downto 16),GP(4), GG(4),m);
  BITSLICE(A(23 downto 20),B(23 downto 20),GC(5),
           S(23 downto 20),GP(5), GG(5),m);
  BITSLICE(A(27 downto 24),B(27 downto 24),GC(6),
           S(27 downto 24),GP(6), GG(6),m);
  BITSLICE_LAST(A(31 downto 28),B(31 downto 28),GC(7),
           C30,S(31 downto 28),GP(7),GG(7),m);


  -- Compute first-level Carries and second-level
  -- generate and propagate.
  -- Use first-level Generate, Propagate, and
  -- second-level carry.
  process(GP, GG, GGC)
    variable TEMP: STD_LOGIC_VECTOR(3 downto 0);
  begin
    CLA(GP(3 downto 0), GG(3 downto 0), GGC(0), TEMP,
        GGP(0), GGG(0));
    GC(3 downto 0) <= TEMP;
  end process;

process(GP, GG, GGC)
    variable TEMP: STD_LOGIC_VECTOR(3 downto 0);
  begin
    CLA(GP(7 downto 4), GG(7 downto 4), GGC(1), TEMP,
        GGP(1), GGG(1));
    GC(7 downto 4) <= TEMP;
  end process;

  -- Compute second-level Carry and third-level
  --   Generate and Propagate
  -- Use second-level Generate, Propagate and Carry-in
  --   (CIN)
  process(GGP, GGG, CIN)
    variable TEMP: STD_LOGIC_VECTOR(3 downto 0);
  begin
    CLA(GGP, GGG, CIN, TEMP, GGGP, GGGG);
    GGC <= TEMP;
  end process;

  -- Assign unused bits of second-level Generate and
  --   Propagate
  GGP(3 downto 2) <= "11";
  GGG(3 downto 2) <= "00";

  -- Compute Carry-out (COUT)
  -- Use third-level Generate and Propagate and
  --   Carry-in (CIN).
  COUT <= GGGG or (GGGP and CIN);
   OVERFLOW <= COUT xor C30;
end BEHAVIOR;
```
`pack_cla.vhd`
```vhdl
library IEEE;
use IEEE.std_logic_1164.all;

package LOCAL is
  constant N:   INTEGER := 4;

  procedure BITSLICE(
      A, B: in std_logic_vector(3 downto 0);
      CIN: in std_logic;
      signal S: out std_logic_vector(3 downto 0);
      signal GP, GG: out std_logic;
	  signal M :in std_logic );
  procedure BITSLICE_LAST(
      A, B: in std_logic_vector(3 downto 0);
      CIN: in std_logic;
      signal S30 :out std_logic;
      signal S: out std_logic_vector(3 downto 0);
      signal GP, GG: out std_logic;
	  signal M :in std_logic);

  procedure PG(
      A, B: in std_logic_vector(3 downto 0);
      P, G: out std_logic_vector(3 downto 0));
  function SUM(A, B, C: std_logic_vector(3 downto 0);
               m:std_logic)
      return std_logic_vector;
  procedure CLA(
      P, G: in std_logic_vector(3 downto 0);
      CIN: in std_logic;
      C: out std_logic_vector(3 downto 0);
      signal GP, GG: out std_logic);
 
end LOCAL;



package body LOCAL is

  -----------------------------------------------
  -- compute sum and group outputs from a, b, cin
  -----------------------------------------------

  procedure BITSLICE(
      A, B: in std_logic_vector(3 downto 0);
      CIN: in std_logic;
      signal S: out std_logic_vector(3 downto 0);
      signal GP, GG: out std_logic;
	  signal M:in std_logic) is

    variable P, G, C: std_logic_vector(3 downto 0);
  begin
    PG(A, B, P, G);
    CLA(P, G, CIN, C, GP, GG);
    S <= SUM(A, B, C,m);
  end;


procedure BITSLICE_LAST(
      A, B: in std_logic_vector(3 downto 0);
      CIN: in std_logic;
      signal S30 :out std_logic;
      signal S: out std_logic_vector(3 downto 0);
      signal GP, GG: out std_logic;
	  signal M : in std_logic) is

    variable P, G, C    : std_logic_vector(3 downto 0);
    variable C31,C30    : std_logic;
      begin 
    PG(A, B, P, G);
    CLA(P, G, CIN, C, GP, GG);
    S30 <=C(2);
    S <= SUM(A, B, C,m);

end;

  -------------------------------------------------
  -- compute propagate and generate from input bits
  -------------------------------------------------

  procedure PG(A, B: in std_logic_vector(3 downto 0);
               P, G: out std_logic_vector(3 downto 0)) is

begin
    P := A or B;
    G := A and B;
  end;

  --------------------------------------------------
  -- Compute sum from the input bits and the carries
  --------------------------------------------------

  function SUM(A, B, C: std_logic_vector(3 downto 0);
               M: std_logic)
   return std_logic_vector is
   variable	temp:std_logic_vector(3 downto 0);
  begin	  
	  if M='0' then
         temp:=A xor B xor C;
	  else
		  temp:=a xor b;
	  end if;
	  return(temp);
  end;

  ------------------------------
  -- 4-bit carry-lookahead block
  ------------------------------

  procedure CLA(
      P, G: in std_logic_vector(3 downto 0);
      CIN: in std_logic;
      C: out std_logic_vector(3 downto 0);
      signal GP, GG: out std_logic) is

    variable TEMP_GP, TEMP_GG, LAST_C: std_logic;
  begin
    TEMP_GP := P(0);
    TEMP_GG := G(0);
    LAST_C := CIN;
    C(0) := CIN;

    for I in 1 to N-1 loop
      TEMP_GP := TEMP_GP and P(I);
      TEMP_GG := (TEMP_GG and P(I)) or G(I);
      LAST_C := (LAST_C and P(I-1)) or G(I-1);
      C(I) := LAST_C;
    end loop;

    GP <= TEMP_GP;
    GG <= TEMP_GG;
  end;     
end LOCAL;
```

## 5) Add Simulation Source: tb_adder32.vhd
Vivado:
Add Sources → Add or Create Simulation Sources → Create File → VHDL → tb_adder32.vhd

> [!IMPORTANT]
> Design your own testbench to verify the VHDL design. You may write the testbench in VHDL or Verilog.


> [!NOTE]
> 1. Build a reference model and use assertion-based verification.
> 2. Include directed corner cases and random test coverage.


## 6) Run Behavioral Simulation (RTL)

Flow Navigator → Simulation → Run Simulation → Run Behavioral Simulation
Confirm:

- No assertion errors
- “All tests PASSED.”

**Deliverable A:** Screenshot or log snippet showing that the behavioral simulation passed.

# Part C — Synthesis and Post-Synthesis Analysis
## 7) Run Synthesis

Flow Navigator → Synthesis → Run Synthesis
Once complete, open:

- Synthesis Report
- Utilization Report
- Timing Summary. If the design is unconstrained, record the available delay information and clearly state the limitation.

> [!NOTE]
> What to record (Benchmark fields)

Create a benchmark table in your lab report using the following fields:
- LUT count
- Carry chain / CARRY4 usage, if reported
- Register / flip-flop count. This design includes input and output registers, so the value is not expected to be zero.
- Timing result, such as critical path delay, WNS, or estimated Fmax if a valid clock constraint is provided.

Metric	Result	Source Report	Notes
RTL simulation	Pass / Fail	Simulation log	
Post-synthesis simulation	Pass / Fail	Simulation log	
LUTs		Utilization Report	
Carry logic / CARRY4		Utilization Report	
Flip-flops		Utilization Report	
Critical path delay / WNS		Timing Summary	
Estimated Fmax		Timing Summary	Only if timing is properly constrained.

> [!IMPORTANT]
> For meaningful Fmax, you need clock constraints. A purely combinational block has no registers; Vivado can still report path delays, but Fmax is best measured when the adder is inside a registered pipeline stage (optional extension below).


## 8) Post‑Synthesis Simulation (Netlist)
This is the core of the lab.
### 8.1 Set the simulation to post-synthesis
In Vivado:
Flow Navigator → Simulation → Run Simulation ▼ dropdown
Choose **Run Post-Synthesis Simulation**.
If Vivado asks for the simulation type, choose **Functional** first. Timing simulation with delays/SDF can be used as an optional extension.
### 8.2 Expected outcomes

- Post-synthesis functional simulation should pass with the same expected results as RTL simulation.
- If differences occur, investigate the likely causes below.

- Uninitialized signals in testbench
- X-propagation differences
- Incorrect reset assumptions (if design had sequential logic)
- Multiple drivers or unresolved signals

# Part D — Benchmark Creation (Required)
## 9) Benchmark Definition
Students must produce a benchmark report with:

- Correctness: pass/fail for RTL sim and post‑synth sim.
- Area: LUTs, carry logic, FFs.
- Timing: critical path delay or WNS; compute estimated Fmax.
- (Optional) Power estimate (requires activity file; can be bonus).

### How to Extract Data
**Utilization:**
Utilization:

Flow → Open Synthesized Design → Report Utilization

Timing:
**Timing:**
Report Timing Summary
If clock constrained, note:

WNS (Worst Negative Slack)
Achieved period / estimated Fmax

