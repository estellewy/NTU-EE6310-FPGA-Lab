# "Hello World" – LED Blinker with PYNQ-Z2 Board
## Goal
Learn the basic Vivado design flow by creating a simple Verilog LED blinker for the PYNQ-Z2 board. This lab covers project creation, Verilog source entry, pin constraints, bitstream generation, and hardware verification on the PYNQ-Z2 board.
## Concept
Use the onboard 125 MHz clock to toggle the four user LEDs on the PYNQ-Z2 board.
## Prerequisites
•	Vivado 2025.2 installed.
•	PYNQ-Z2 board available and connected through USB/JTAG.
•	PYNQ-Z2 board files installed in Vivado.
•	Basic understanding of Verilog modules and XDC constraint files.
# 1. Vivado 2025.2 Tool Setup
Create a Vivado project by following the setup guide here: [Vivado](/tutorials/Vivado_setup.md). Open Vivado, select **Create Project**, and choose **PYNQ-Z2** as the target board.

<div align="center">
  <img src="/pics/examples/pynqz2_helloworld/vivado4.png" width="800" />
</div>


<div align="center">
  <img src="/pics/examples/pynqz2_helloworld/vivado1.png" width="800" />
</div>




# 2. Verilog Code (led_blink.v)

Use the following Verilog code to create a simple LED blinking design.
```verilog

`timescale 1ns / 1ps

module led_blink (
    input wire clk,      // 125 MHz Clock
    input wire rst,      // Reset Button
    output reg [3:0] led // 4 User LEDs
    );

    // Parameters
    // With a 125 MHz clock, counting to 62,499,999 creates approximately a 0.5-second interval.
    // Since the LED state toggles every 0.5 seconds, the full ON/OFF blink cycle is approximately 1 second.
    parameter CNT_MAX = 62_499_999; 

    reg [25:0] counter;
    reg led_toggle;

    // Clock Divider Logic
    always @(posedge clk or posedge rst) begin
        if (rst) begin
            counter <= 0;
            led_toggle <= 0;
        end
        else begin
            if (counter == CNT_MAX) begin
                counter <= 0;
                led_toggle <= ~led_toggle; // Toggle state
            end
            else begin
                counter <= counter + 1;
            end
        end
    end

    // Assign toggle state to all 4 LEDs
    always @(posedge clk or posedge rst) begin
        if (rst)
            led <= 4'b0000;
        else
            led <= {4{led_toggle}}; // Broadcast toggle to all LEDs
    end

endmodule
```

# 3. Constraints File (pynq_z2.xdc)
You must map signals to the correct pins for the PYNQ-Z2.

You can download the PYNQ-Z2 XDC constraint template from: [XDC constraint](https://pynq.readthedocs.io/en/v3.0.0/overlay_design_methodology/board_settings.html)

<div align="center">
  <img src="/pics/examples/pynqz2_helloworld/vivado2.png" width="800" />
</div>

In the Vivado project, add the constraint file as shown below. Make sure the `clk`, `rst`, and `led` signal names in the XDC file match the signal names defined in the Verilog file.
<div align="center">
  <img src="/pics/examples/pynqz2_helloworld/vivado3.png" width="800" />
</div>

```
## Clock Signal

set_property -dict { PACKAGE_PIN H16   IOSTANDARD LVCMOS33 } [get_ports { clk }]; #IO_L13P_T2_MRCC_35 Sch=sysclk
create_clock -add -name sys_clk_pin -period 8.00 -waveform {0 4} [get_ports { clk }];

## Reset (Optional: Can use a button or tie high)
# Using Button 0 (BTN0) as reset if desired, otherwise remove and tie in code
set_property PACKAGE_PIN D19 [get_ports rst] 
set_property IOSTANDARD LVCMOS33 [get_ports rst]

## LEDs (LD0 - LD3)
set_property -dict { PACKAGE_PIN R14   IOSTANDARD LVCMOS33 } [get_ports { led[0] }]; #IO_L6N_T0_VREF_34 Sch=led[0]
set_property -dict { PACKAGE_PIN P14   IOSTANDARD LVCMOS33 } [get_ports { led[1] }]; #IO_L6P_T0_34 Sch=led[1]
set_property -dict { PACKAGE_PIN N16   IOSTANDARD LVCMOS33 } [get_ports { led[2] }]; #IO_L21N_T3_DQS_AD14N_35 Sch=led[2]
set_property -dict { PACKAGE_PIN M14   IOSTANDARD LVCMOS33 } [get_ports { led[3] }]; #IO_L23P_T3_35 Sch=led[3]
```
# 4. Run Implementation and Generate Bitstream
In the Vivado Flow Navigator, click **Run Implementation**. After implementation completes successfully, click **Generate Bitstream**.

<div align="center">
  <img src="/pics/examples/pynqz2_helloworld/vivado5.png" width="400" />
</div>

# 5. Download the Bitstream to the PYNQ-Z2 Board
Open **Hardware Manager**, then click **Open Target** to connect to the PYNQ-Z2 board.
Once the hardware target is connected, click **Program Device** and select the generated bitstream file.
<div align="center">
  <img src="/pics/examples/pynqz2_helloworld/vivado6.png" width="600" />
</div>

# 6. Verify the Output
After the device is programmed successfully, the four user LEDs on the PYNQ-Z2 board should start blinking immediately. The LEDs should toggle approximately every 0.5 seconds, producing a full ON/OFF cycle of about 1 second.
## Troubleshooting

•	Check that the PYNQ-Z2 board is powered on and properly connected.
•	Confirm that the correct PYNQ-Z2 board or device part was selected in Vivado.
•	Verify that the clock pin, reset pin, and LED pins in the XDC file match the PYNQ-Z2 board definition.
•	Make sure the reset button is not continuously held down.
•	Confirm that synthesis, implementation, and bitstream generation completed without critical errors.
•	If the LEDs do not blink, recheck that the signal names in the Verilog file match the port names in the constraint file.
## Optional Challenges

•	Change the blink frequency by modifying `CNT_MAX`.
•	Make the four LEDs blink in sequence instead of blinking together.
•	Add a switch input to enable or disable LED blinking.
•	Use different blink patterns to represent different counter states.



