# Vivado Tutorial
Download Vivado from https://www.xilinx.com/support/download.html. For this lab, we recommend installing Vivado™ Edition 2025.2, as this version will be used in the later sessions.

<div align="center">
  <img src="/pics/lab1/download1.png" width="600" />
</div>

<div align="center">
  <img src="/pics/lab1/download2.png" width="500" />
</div>


After installation, obtain a free evaluation license by following the instructions provided on the download page.
Before starting the tutorial, confirm that Vivado opens successfully and that the required device support for the Zynq-7000/ZedBoard platform is available. This will help avoid project creation or implementation issues later in the lab.

## Introduction
In this lab, you will create a simple digital design using Xilinx Vivado software. A typical digital design flow includes creating a new project, adding source design files, running behavioral simulation, performing RTL analysis, running synthesis, adding constraints, running implementation, performing timing simulation, generating a bitstream, and configuring the FPGA.
In this tutorial, you will go through the early stages of this flow using the Zynq-7000 All Programmable SoC based ZedBoard as the target platform. The typical design flow is shown below, and this tutorial focuses on the first three steps.

<div align="center">
  <img src="/pics/lab1/steps.png" width="600" />
</div>


## General Flow
### Create A New Project
1. Open Vivado from the Windows Start menu.
    - Start > All Programs > Vivado 2025.2

2. Click Create New Project to start the wizard. 

 <div align="center">
  <img src="/pics/lab1/vivado1.png" width="600" />
</div>
3. The Create a New Vivado Project dialog box will appear. Click Next.
<div align="center">
  <img src="/pics/lab1/vivado3.png" width="600" />
</div>

4. Enter D:/2026/FPGAlab, or your preferred folder path, in the Project location field.
5. Enter tutorial in the Project name field. Make sure the Create Project Subdirectory box is checked, then click Next.

<div align="center">
  <img src="/pics/lab1/vivado2.png" width="600" />
</div>

6. Select the RTL Project option, check the Do not specify sources at this time box in the Project Type form, and click Next.

<div align="center">
  <img src="/pics/lab1/vivado4.png" width="600" />
</div>

7. Select the target device or board for the project. For this tutorial, choose the ZedBoard/Zynq-7000 target that matches your lab hardware, then click Next.

 <div align="center">
  <img src="/pics/lab1/vivado5.png" width="600" />
</div>

8. Review the New Project Summary dialog box, then click Finish.

 <div align="center">
  <img src="/pics/lab1/vivado6.png" width="600" />
</div>

### Add Source Design File

1. Click Add Sources under the Project Manager tasks of the Flow Navigator pane.

  <div align="center">
  <img src="/pics/lab1/vivado7.png" width="800" />
</div>

2. Select the Add or Create Design Sources option and click Next.

  <div align="center">
  <img src="/pics/lab1/vivado8.png" width="800" />
</div>

3. In the Add Sources Files form, click the Create Files button.


   <div align="center">
  <img src="/pics/lab1/vivado9.png" width="800" />
   </div>

4. Set the File type to Verilog and input the File name such as top, and click OK.

  <div align="center">
  <img src="/pics/lab1/vivado10.png" width="800" />
</div>

5. Click Finish.

   <div align="center">
  <img src="/pics/lab1/vivado11.png" width="800" />
</div>

6. In I/O Port Definition of the pop-up Define Module, enter the design module required port, and set the port, if the port is bus type, check the Bus option, and set the MSB and LSB based on the bus width. Click OK when finished.

  <div align="center">
  <img src="/pics/lab1/vivado12.png" width="800" />
</div>

7. Double click the new created source file top and open it.

   <div align="center">
  <img src="/pics/lab1/vivado13.png" width="800" />
</div>

8. Now you can type in your own Verilog design code.

  <div align="center">
  <img src="/pics/lab1/vivado14.png" width="800" />
</div>

9. Save the file

```

module top(
    input a,
    input b,
    output [5:0] x
    );
    assign x[0] = a | b;
    assign x[1] = a |(~b);
    assign x[2] = a ^ b;
    assign x[3] = a ^(~b);
    assign x[4] = a & b;
    assign x[5] = a &(~b);
endmodule

```

### Behavioral Simulation
Behavioral simulation is used to verify the logic of your design before synthesis and implementation. In this section, you will create a Verilog testbench, apply different input combinations to the design, and observe the output waveform in the Vivado simulator.
1. Click **Add Sources** under the **Project Manager** tasks in the **Flow Navigator** pane.

  <div align="center">
  <img src="/pics/lab1/vivado15.png" width="600" />
</div>

2. Select **Add or Create Simulation Sources**, then click **Next**.

  <div align="center">
  <img src="/pics/lab1/vivado16.png" width="800" />
</div>

3. In the **Add Sources Files** window, click **Create File**.
 
  <div align="center">
  <img src="/pics/lab1/vivado17.png" width="800" />
</div>

4. Set **File type** to **Verilog**, enter a file name such as `testbench`, then click **OK**.

  <div align="center">
  <img src="/pics/lab1/vivado18.png" width="800" />
</div>

5. Review the simulation source file entry, then click **Finish**.

  <div align="center">
  <img src="/pics/lab1/vivado19.png" width="800" />
</div>

6. When the module definition dialog appears, click **OK**.

  <div align="center">
  <img src="/pics/lab1/vivado20.png" width="800" />
</div>

7. If Vivado asks whether to continue without defining ports, click **Yes**. The testbench does not need external ports because it drives the design internally.

  <div align="center">
  <img src="/pics/lab1/vivado21.png" width="800" />
</div>

8. Double-click the newly created simulation source file, `testbench`, to open it. Enter the testbench code shown below.

  <div align="center">
  <img src="/pics/lab1/vivado22.png" width="800" />
</div>

9. Save the file before running simulation.

```verilog
module testbench();
      reg a;
      reg b;
      wire [5:0] x;
      top uut_top(
                .a(a),
                .b(b),
                .x(x));
      initial
      begin
          a = 0;
          b = 0;
          #10;
          a = 0;
          b = 1;
          #10;
          a = 1;
          b = 0;
          #10;
          a = 1;
          b = 1;
          #10;
      end
endmodule
```
**Note:** This testbench applies all four combinations of inputs `a` and `b`. Each combination is held for 10 ns so that the waveform is easy to observe.

10. Select **Simulation Settings** under the **Project Manager** tasks in the **Flow Navigator** pane. The **Project Settings** window will open and display the simulation properties.

  <div align="center">
  <img src="/pics/lab1/vivado23.png" width="800" />
</div>

11. Select the **Simulation** tab, set **Simulation Run Time** to `1000 ns`, then click **OK**.

  <div align="center">
  <img src="/pics/lab1/vivado24.png" width="800" />
</div>

12. In the **Flow Navigator** pane, select **Run Simulation > Run Behavioral Simulation**.

  <div align="center">
  <img src="/pics/lab1/vivado25.png" width="800" />
</div>

13. Vivado will compile the design source file and the testbench, then launch the simulator. If there are no errors, you should see waveform results similar to the example below.

  <div align="center">
  <img src="/pics/lab1/vivado26.png" width="800" />
</div>
**Checkpoint:** Confirm that the waveform changes every 10 ns and that output `x` updates according to the logic defined in the `top` module.
