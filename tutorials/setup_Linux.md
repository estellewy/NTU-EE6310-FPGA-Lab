# Vivado and Vitis Installation Guide

A step-by-step reference for installing AMD/Xilinx Vivado and Vitis 2025.2 on an
Ubuntu machine.

> Note: Section 2 must be repeated twice, once when downloading Vivado and then again to launch the installer for Vitis.

## Section 1. Download the installer

1. Go to the [AMD Downloads page](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2025-2.html).
2. Scroll Down and Download the **"AMD Unified Installer for FPGAs & Adaptive SoCs"** —
   the **Linux Self Extracting Web Installer** (`.bin`). *Second Option Below*

<img width="933" height="320" alt="image" src="https://github.com/user-attachments/assets/ab083e88-2e38-459e-b4be-1a68b3efefb7" />


3.You will be prompted to log in with an AMD account (create one if needed).

  <img width="287" height="573" alt="image" src="https://github.com/user-attachments/assets/ebeae26a-de88-4dc5-8cad-ec1bdc1a3f98" />
  

4. You will be redirected to verify your name and address. Click on **Download** once verified.

<img width="890" height="220" alt="image" src="https://github.com/user-attachments/assets/32c48242-3138-4e4a-a9b8-674318e225b9" />



## Section 2. Run the installer

From a terminal on the desktop, navigate into the directory where the installer was downloaded. For example, if the directory was Downloads run the following:

```bash
cd Downloads
```

Once you are in the right directory, run the following, which makes the installed .bin file executable and launches the Installation Wizard
```bash
chmod +x FPGAs_AdaptiveSoCs_Unified_*_Lin64.bin  
./FPGAs_AdaptiveSoCs_Unified_*_Lin64.bin          # THIS launches the GUI
```

> `chmod` is silent — it only sets permissions. The **second** line runs it.
> If `./...` fails, run `ls -l` to confirm the exact filename of the Downloaded file


## Section 3a.  Installation Wizard (Vivado)

1. Once the wizard pops up in this screen , Click **Next**.

<img width="894" height="639" alt="image" src="https://github.com/user-attachments/assets/640d11ba-a575-4be5-b515-8bf661370155" />


2. Sign in with your AMD Account and click **Next**

<img width="894" height="639" alt="image" src="https://github.com/user-attachments/assets/e40bcd0c-c888-4237-8171-52e6cf4aa5ed" />


3. Choose the **Vivado** Option. *Option 2 here*

<img width="894" height="639" alt="image" src="https://github.com/user-attachments/assets/918f519d-75e9-48af-ab5e-1080008b85fc" />



4. Choose the **Vivado Standard** version

<img width="894" height="639" alt="image" src="https://github.com/user-attachments/assets/8419595a-8899-4833-8d57-69a8b1d2d899" />


5. Choose the *SoC* under the Devices Tab

<img width="894" height="639" alt="image" src="https://github.com/user-attachments/assets/82ab25b7-f7d5-4792-a78f-c4059e1f5b01" />


6. Review and Accept the **Terms & Conditions** and Finish the Installation.

<img width="924" height="637" alt="image" src="https://github.com/user-attachments/assets/d1ee5e83-5b31-4792-ac3a-5ad75f84624c" />


7. Select your preferred directory for installation

<img width="894" height="639" alt="image" src="https://github.com/user-attachments/assets/0808fbaa-1029-4b73-966f-a5d33229adcd" />


8. Once the installation is completed, you may get the following popup.

<img width="677" height="120" alt="image" src="https://github.com/user-attachments/assets/ef4559a6-be65-48b8-a4b6-22d97447eeab" />


9. If this warning pops up, navigate to the **directory to where the software has been installed**

```bash
cd Your_Directory/2025.2/Vivado/Scripts
```

10. Run the following line, which runs the script

```bash
sudo ./installLibs.sh
```


## Section 3b.  Installation Wizard (Vitis Embedded)

1. Once the wizard pops up in this screen , Click **Next**.

<img width="894" height="639" alt="image" src="https://github.com/user-attachments/assets/640d11ba-a575-4be5-b515-8bf661370155" />


2. Sign in with your AMD Account and click **Next**

<img width="894" height="639" alt="image" src="https://github.com/user-attachments/assets/e40bcd0c-c888-4237-8171-52e6cf4aa5ed" />


3. Choose the **Vitis Embedded** Option. *Option 3 here*

<img width="934" height="533" alt="image" src="https://github.com/user-attachments/assets/92acdee3-3853-4860-98f3-ec9b2accc5e1" />


4. Review and Accept the **Terms & Conditions** and Finish the Installation.

<img width="932" height="453" alt="image" src="https://github.com/user-attachments/assets/e057835d-fb68-4058-933e-d4c7e72248b6" />


5. Select your preferred directory for installation

<img width="931" height="573" alt="image" src="https://github.com/user-attachments/assets/2b660510-fdda-4dc5-aa98-9f827cda9de1" />


6. Once the installation is completed, you may get the following popup.

<img width="677" height="120" alt="image" src="https://github.com/user-attachments/assets/ef4559a6-be65-48b8-a4b6-22d97447eeab" />


7. If this warning pops up, navigate to the **directory to where the software has been installed**

```bash
cd Your_Directory/2025.2/Vitis/Scripts
```

8. Run the following line, which runs the script

```bash
sudo ./installLibs.sh
```


