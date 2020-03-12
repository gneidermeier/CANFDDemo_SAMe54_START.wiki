# Introduction
The [Microchip SAMe54 Xplained Pro](https://www.microchip.com/DevelopmentTools/ProductDetails/ATSAME54-XPRO) is a hardware platform for evaluation of SAM D5x and SAME5x MCUs. The [SAM E MCU](https://www.microchip.com/design-centers/32-bit/sam-32-bit-mcus/sam-e-mcus) is a family of MCUs based on 32-bit ARM Cortex M4 core introduced by Atmel, but now acquired and incorporated into the Microchip product line. The SAMe54 XP eval board is supported in [MPLAB X IDE](https://www.microchip.com/mplab/mplab-x-ide) with a variety of reference projects. This guide will follow the setup of MPLAB X and bringing up the example software for demonstration of the CAN bus.

# Requirements
The intent of this document is to provide a quick guide to setup and configure the MPLAB environment and all required software tools to work with the SAMe54 XP - so no previous previous requirements are necessary.  

_**Optional**_ - setup CAN bus. In [the introductory tutorial](https://github.com/gneidermeier/CANFDDemo_SAMe54_START/wiki/CAN-bus-demo-on-SAMe54-Xplained-Pro) of this series, a minimal CAN bus was connected between the SAMe54 XP and the PC using the [Peak System USB to CAN adapter](https://www.peak-system.com/PCAN-USB.199.0.html?&L=1). Please refer to appropriate section of that document to ensure that the CAN bus hardware and cabling is setup correctly.

# Setup
## MPLAB-X
Links to MPLAB-X and related software install packages will be found on the [Microchip Developer Help website](https://microchipdeveloper.com/harmony3:same54-getting-started-training-module), specifically "Peripheral Libraries on SAM D5x/E5x" section. Open the web page and scroll down to "Software Tools" (under >Materials) to find download links for _MPLAB X_ and _MPLAB XC32_ installers.

This guide was prepared in support of the Windows 10 environment, so the following installers were downloaded for MPLAB X and MPLAB XC32 (under "Software Tools"):
- MPLABX-v5.30-windows-installer
- xc32-v2.30-full-install-windows-installer

Getting started: 
 - run the MPLABX installer, which upon completion will offer additional websites to additional downloads for additional downloads e.g. XC32 and MPLAB® Harmony v3.
 - after the MPLABX installation completes, run the installer for XC32. When prompted, select **Free mode**

## MPLAB Harmony Configurator (MHC3) plugin
After completing MPLAB X and XC32 installs, the MPLAB Harmony Configurator (MHC3) plug-in should be installed. Detailed instructions can be found on [microchipdeveloper.com/harmony3:mhc-overview#install](https://microchipdeveloper.com/harmony3:mhc-overview#install) section of Microchip 
Developer Help website. The plug-in is installed from within the MPLAB X IDE, so be sure MPLAB X is installed first. (Note: the online instructions are fairly clear that Harmony Configurator 3 is to be installed and not the previous version 2)

## MPLAB Harmony Framework
After installing the MPLAB Harmony Configurator (MHC3) plug-in, continue following instructions in the section [_Download MPLAB Harmony Framework_](https://microchipdeveloper.com/harmony3:mhc-overview). In the _Harmony Content Manager_ dialog box, be sure that **Framework Path** is set to a suitable _**user directory**_ (e.g. _C:\Users\gneidermeier\Microchip-MPLAB-Harmony_). The remote URL for downloading should be set to [https://github.com/microchip-mplab-harmony](https://github.com/microchip-mplab-harmony).

The Harmony Content Manager plug-in dialog should open with items _mhc_, _devpacks_, and _csp_ selected for download. Click download for these items (requires acceptance checkbox for software license to continue download).

# Opening a demo project in MPLAB X
Open a project in MPLAB X IDE by selecting _Open Project_ from under the _File_ menu. Demo apps should be available downloaded into _Microchip-MPLAB-Harmony_ directory (this would be the _**user directory**_ that was setup in the _Harmony Content Manager_ plugin installation). In MPLAB X Open Project dialog, try browsing to the MPLAB _**user directory**_ e.g. _C:\Users\gneidermeier\Microchip-MPLAB-Harmony\csp\apps_. 

Underneath the MPLAB user directory hierarchy, the demo projects are organized according to peripheral module e.g. _Microchip-MPLAB-Harmony\csp\apps\can_. The CAN bus peripheral has several demo apps available - open the > CAN-normal-operation-blocking project e.g. _C:\...\Microchip-MPLAB-Harmony\csp\apps\can\can_normal_operation_blocking\firmware_, select the project file for SAM e54 Xplained-Pro, (**sam_e54_xpro.X**) and click **Open Project**.

# Setting Device Firmware Pack
At this point, the 'can_demo_sam_e54_xpro' project should be open in MPLAB X IDE. However, it is possible that the DFP (Device Firmware Pack) loaded in the previous steps may actually be newer (and incompatible) with the DFP configured for the example project - the error message seen would be something like `load error: SAME54_DFP 3.0.27 is used in the configuration and it is not installed`.

Follow these additional steps to install compatible DFP (Device Firmware Pack) version:
* In MPLAB-X, open **[File | Project Properties]** and expand the hierarchy under **_Conf: [sam_e54_xpro]_**. In the _Packs_ pane, find _SAME54_DFP_. My setup had SAME54_DFP v3.1.43 installed by default. Close the Project Properties window to continue.
* To install a new DFP pack version: in MPLAB-X IDE open **[Tools | Packs]**, click **_Check for Updates_**. The search box can be used e.g. search "same54" to locate _SAME54_DFP_ in the available packs. To install DFP 3.0.27 for the SAMe54-XP, click the **_Install_** hypertext to the right of the _3.0.27_ line item.

Once the 3.0.27 pack is downloaded and installed, open open **[File | Project Properties]**  to confirm installation of DFP 3.0.27. 

Choose **Debug->Debug Project** to run/debug the firmware.

** MONITORING CAN BUS

Open the PCAN-View program and connect the CAN bus with default settings and 500kBit/s bitrate. 
Open a terminal emulator program on the host, connect to the EDBG virtual COM port, and configure the session connection for 115200 bit/s. If configured properly, the menu text will be printed from the demo firmware on the e54 board.

Press '1' to Transmit a CAN message (standard ID). Message ID is fixed at $469 and should be displayed in Receive pane of PCAN-View.

Create a new message to transmit from PCAN-View. This needs to be a standard ID message for now (firmware on e54 is fixed to standard ID). Set the message for periodic transmission at e.g. 1000mS. Each press of '2' on the terminal emulator should display the text (ID and data byes) of the received message. 
