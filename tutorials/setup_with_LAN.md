# Overview
This guide outlines how to establish a direct local network connection between a Windows laptop and a PYNQ-Z2 board using a standard Ethernet cable.
Note: When the laptop is connected directly to the PYNQ-Z2 board through Ethernet, the laptop may not have internet access unless another network adapter is available.
## 1. Burn the PYNQ Image to the SD Card
Refer to the guide at **https://pynq.readthedocs.io/en/v2.5.1/appendix.html#writing-the-sd-card-image** for instructions on writing the PYNQ image to the SD card.

## 2. Insert the SD Card into the Board
1. Insert the freshly flashed MicroSD card into the slot on the underside of the PYNQ-Z2 board.
2. **Important:** Ensure the boot jumper (located near the HDMI port) is set to the **SD** position.
3. **Important:** Ensure the power jumper (located near SW0 and SW1) is set to the **USB** position. It should cover the **middle** and the **USB** pins.
4. Connect the Ethernet cable from the board to your laptop.
5. Connect the Micro-USB cable to power the board, then turn the power switch ON. You should see a red LED turn on.
6. Wait for 1–2 minutes. You should see the blue and green LEDs blinking. The blue LEDs will then turn off, leaving the green LEDs ON. This indicates that the board has booted successfully.

## 3. Assign a Static IP Address to Your Laptop
1. Press **Windows Key + R**. The Run dialog box appears. Type **ncpa.cpl**, then press **Enter**. This opens *Control Panel\Network and Internet\Network Connections*.
2. Right-click **Ethernet**, then select **Properties**.
3. In the list, click on **Internet Protocol Version 4 (TCP/IPv4)** to highlight it, then click the **Properties** button.
4. Select **Use the following IP address**, then enter the following settings:
   * **IP address:** `192.168.2.100`
   * **Subnet mask:** `255.255.255.0`
   * The PYNQ-Z2 board uses the static IP address `192.168.2.99`.
5. Click **OK**, then close the properties window.

## 4. Access the PYNQ-Z2 Board
1. Open a web browser and navigate to **192.168.2.99**.
2. If prompted, log in using the password **xilinx**.
## 5. Troubleshooting Tips
* If the browser cannot open **192.168.2.99**, check that the Ethernet cable is connected securely.
* Confirm that the laptop IP address is set to **192.168.2.100** and the subnet mask is **255.255.255.0**.
* Wait 1–2 minutes after powering on the board before opening the browser.
* Check that the boot jumper is set to **SD** and the power jumper is set to **USB**.
## Completion
You are now connected to the PYNQ-Z2 board and can access its file system and Python development environment.


