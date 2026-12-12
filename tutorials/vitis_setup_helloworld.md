# Lab Guide: Hello World on PYNQ-Z2 Board Using Vitis 2025.2

## Objective
Learn how to design a basic Zynq-7000 hardware system in Vivado, create a standalone software platform in Vitis, and debug a C-based “Hello World” application on the PYNQ-Z2 board.

- **Target board:** PYNQ-Z2 (XC7Z020)
- **Tools:** AMD Vivado 2025.2 and AMD Vitis 2025.2. The Vivado and Vitis versions must match.
- **Programming language:** C, using the standalone BSP

## 1. Prerequisites
### Hardware
1. PYNQ-Z2 board
2. Micro-USB cable for JTAG programming and UART communication. Use the port labeled **PROG UART** on the board.
3. 5 V / 2 A power supply, either through the barrel jack or Micro-USB, depending on the board revision.
4. Windows 10 or Windows 11 PC, 64-bit.
### Software and Drivers
1. Vivado 2025.2 and Vitis 2025.2 installed.
2. Xilinx cable drivers and USB serial port drivers installed.
3. Open **Windows Device Manager** and verify that a USB Serial Port appears under **Ports (COM & LPT)**. You should also see **Xilinx Cable** or **Digilent A/D** under the USB-related devices.

<div align="center">
  <img src="/pics/examples/vitis/vitis1.png" width="500" />
</div>


## 2. Part 1: Hardware Design in Vivado 2025.2
### Step 1: Create a Vivado Project
1. Launch Vivado 2025.2.
2. Click **Create Project**.
3. Enter the project name: `pynq_z2_hw`.
4. For **Project Type**, select **RTL Project**.
5. On the board selection page, search for and select **PYNQ-Z2**. This is important because it enables automatic board-level pin configuration.
6. Click **Finish**.
<div align="center">
  <img src="/pics/examples/vitis/vitis2.png" width="800" />
</div>

<div align="center">
  <img src="/pics/examples/vitis/vitis3.png" width="800" />
</div>

### Step 2: Create the Block Design
1. In the **Flow Navigator** on the left, click **Create Block Design**. Name the design `system`, then click **OK**.
<div align="center">
  <img src="/pics/examples/vitis/vitis4.png" width="800" />
</div>

2. In the diagram area, click **Add IP** or right-click and select **Add IP**. Search for `zynq`, then double-click **Zynq Processing System**.
<div align="center">
  <img src="/pics/examples/vitis/vitis5.png" width="800" />
</div>

3. Configure the Zynq Processing System:
   - Double-click `processing_system7_0`.
   - Under **MIO Configuration**, enable **UART1**.

<div align="center">
  <img src="/pics/examples/vitis/vitis6.png" width="800" />
</div>
   - Click **Preset**, apply the default preset for the selected PYNQ-Z2 board, and click **OK**.
<div align="center">
  <img src="/pics/examples/vitis/vitis7.png" width="800" />
</div>
4. Click **Run Block Automation** and accept the recommended settings.
<div align="center">
  <img src="/pics/examples/vitis/vitis8.png" width="800" />
</div>
5. Connect `M_AXI_GP0_ACLK` to `FCLK_CLK0` as shown below.
<div align="center">
  <img src="/pics/examples/vitis/vitis9.png" width="800" />
</div>

### Step 3: Create the HDL Wrapper
1. Vivado requires a top-level Verilog or VHDL wrapper before generating the bitstream.
2. In the **Sources** window, expand **Design Sources**.
3. Right-click `system.bd`.
4. Select **Create HDL Wrapper**.
5. Select **Let Vivado manage wrapper and auto-update**, then click **OK**.
<div align="center">
  <img src="/pics/examples/vitis/vitis10.png" width="800" />
</div>
6. Verify that `system_wrapper.v` appears and is marked as the top module.

### Step 4: Generate the Bitstream
1. In the **Flow Navigator**, click **Generate Bitstream**.
2. Click **OK** to start the process. Bitstream generation may take 5–10 minutes.
**Expected result:** The bitstream is generated successfully without critical errors.
### Step 5: Export the Hardware
1. Go to **File → Export → Export Hardware**.
2. Select **Include bitstream**.
3. Click **OK**.
4. Save the `.xsa` file to a known location, for example: `D:\PYNQ_Lab\pynq_z2_hw.xsa`.
<div align="center">
  <img src="/pics/examples/vitis/vitis11.png" width="800" />
</div>

## 3. Part 2: Software Platform and Application in Vitis 2025.2
### Step 1: Create the Platform Project
1. Launch the Vitis 2025.2 IDE.
2. Set the workspace, for example: `D:\PYNQ_Lab\sw`.
<div align="center">
  <img src="/pics/examples/vitis/vitis12.png" width="800" />
</div>

3. Go to **File → New → Platform Project**.
4. Enter the platform project name: `pynq_z2_platform`.
<div align="center">
  <img src="/pics/examples/vitis/vitis13.png" width="800" />
</div>
5. For **Hardware**, browse to and select the `.xsa` file exported from Vivado.
<div align="center">
  <img src="/pics/examples/vitis/vitis14.png" width="800" />
</div>
6. For **Processor**, select `ps7_cortexa9_0`.
7. For **OS**, select **standalone**.
8. Click **Finish**.
<div align="center">
  <img src="/pics/examples/vitis/vitis15.png" width="800" />
</div>

9. Build the platform project.
10. Right-click `pynq_z2_platform` in the Explorer view.
11. Select **Build Project**.
12. Wait until the Console shows **Platform build completed**. Skipping this step may cause template or BSP-related errors later.
**Expected result:** The platform project builds successfully and is ready to be used by the application project.
### Step 2: Create the Application Project
1. Go to **File → New → Application Project**.
2. Enter the application project name: `hello_world_app`.
<div align="center">
  <img src="/pics/examples/vitis/vitis16.png" width="800" />
</div>

3. For **Platform**, select `pynq_z2_platform`.
<div align="center">
  <img src="/pics/examples/vitis/vitis17.png" width="800" />
</div>
4. For **Domain**, select `ps7_cortexa9_0`.
<div align="center">
  <img src="/pics/examples/vitis/vitis18.png" width="800" />
</div>
5. On the source code page, skip source code creation for now. The source file will be added or edited later.
6. Click **Finish**.
<div align="center">
  <img src="/pics/examples/vitis/vitis19.png" width="800" />
</div>

### Step 3: Write the Application Code
1. In the `hello_world_app` project, expand the `src` folder.
2. Open `helloworld.c`, or create a new source file named `helloworld.c`, as shown below.
<div align="center">
  <img src="/pics/examples/vitis/vitis20.png" width="800" />
</div>

```
#include <stdio.h>
#include "xparameters.h"

int main(void)
{
    // Print to UART
    print("=== PYNQ-Z2 Hello World ===\n\r");
    print("System initialized successfully.\n\r");
    
    int count = 0;
    
    while(1)
    {
        count++;
        
        // Print every 1 million cycles to avoid flooding UART
        if(count % 1000000 == 0)
        {
            printf("Counter: %d\n\r", count);
        }
        
        // [Debug Task] Set a breakpoint on the line below to inspect 'count'
    }
    
    return 0;
}
```
In this example, `print()` is used for simple UART messages from the standalone BSP, while `printf()` is used for formatted output.
3. Build the application project.
4. Right-click `hello_world_app` and select **Build Project**.
5. Confirm that the Console reports **0 Errors**.
**Expected result:** The application builds successfully and produces an executable file for the selected standalone domain.
## 4. Part 3: Debugging and Serial Terminal
### Step 1: Connect the Hardware
1. Connect the PYNQ-Z2 board to the PC using the **PROG UART** Micro-USB port.
2. Power on the board by setting **SW1** to **ON**, or power it through USB if your board is configured that way.
3. Verify that both the JTAG device and the COM port are detected in Windows Device Manager.
### Step 2: Configure the Serial Terminal
1. Do not confuse the Serial Terminal with the Console view. The Console shows build and debug messages, while the Serial Terminal shows UART output from the board.
2. In Vitis, go to **View → Command Palette...**
<div align="center">
  <img src="/pics/examples/vitis/vitis21.png" width="800" />
</div>
3. Search for **Serial Monitor**. Select the COM port shown in Device Manager, for example `COM4`, and set the baud rate to `115200`.
<div align="center">
  <img src="/pics/examples/vitis/vitis22.png" width="800" />
</div>

### Step 3: Start Debugging
1. Set a breakpoint.
2. Open `helloworld.c`.
3. Double-click the left margin next to `printf("Counter: %d\n\r", count);` to set a breakpoint.
<div align="center">
  <img src="/pics/examples/vitis/vitis23.png" width="800" />
</div>
4. Launch the debug session.
5. Do **not** click the **Run** button.
6. Click the green **Debug** icon in the toolbar, or press **F11**.
<div align="center">
  <img src="/pics/examples/vitis/vitis24.png" width="800" />
</div>

### Expected Debug Behavior
1. The application is downloaded to the PYNQ-Z2 board.
2. Program execution pauses at the breakpoint.
3. The Serial Terminal displays the initial messages, including `=== PYNQ-Z2 Hello World ===`.
(4) Monitor "count" value under local
<div align="center">
  <img src="/pics/examples/vitis/vitis25.png" width="800" />
</div>

**Terminate:**\
Click the Red Square in the Debug view to stop the session.

### Step 4: Terminate the Debug Session
1. Click the red square in the Debug view to stop the session.
2. Confirm that the debug session has ended before disconnecting or powering off the board.
## 5. Troubleshooting
- **Board is not detected by JTAG:** Check the Micro-USB connection, confirm that the board is powered on, and verify that the Xilinx/Digilent cable drivers are installed.
- **COM port is not visible:** Reconnect the USB cable, check Windows Device Manager, and confirm that the correct USB serial driver is installed.
- **No UART output appears:** Confirm that UART1 is enabled in the Zynq Processing System, the correct COM port is selected, and the baud rate is set to `115200`.
- **Platform build fails:** Rebuild the platform project and ensure that the `.xsa` file was exported with the bitstream included.
- **Breakpoint is not hit:** Make sure the application was launched in Debug mode, not Run mode, and confirm that the breakpoint is placed on executable code.
## 6. Summary
In this lab, you created a basic Zynq-7000 hardware design in Vivado, exported the hardware with the bitstream, built a standalone software platform in Vitis, and debugged a C-based Hello World application on the PYNQ-Z2 board. You also verified UART output through the Serial Terminal and inspected runtime variables using the Debug view.


