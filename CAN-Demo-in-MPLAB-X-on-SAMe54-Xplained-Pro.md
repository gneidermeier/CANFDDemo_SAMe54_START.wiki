SAMe54 Xplained Pro is supported in MPLAB X IDE. Sample projects are provided for a number of SAM and PIC32 series chips, including the SAM_e54. This guide will follow the setup of MPLAB X and bringing up the example software for demonstration of the CAN bus.

Setup
My starting point for this activity was the [Microchip Developer Help website](https://microchipdeveloper.com/harmony3:same54-getting-started-training-module), specifically "Peripheral Libraries on SAM D5x/E5x" section. Open the web page and scroll down to "Software Tools" to find download links for _MPLAB X_ and _MPLAB XC32_.

The following (Windows) installers were downloaded for MPLAB X and MPLAB XC32 (under "Software Tools"):
- MPLABX-v5.30-windows-installer
- xc32-v2.30-full-install-windows-installer

Run the MPLABX installer, which upon completion will offer additional websites to additional downloads for additional downloads e.g. XC32 and MPLAB® Harmony v3

Install XC32 and select **Free mode**

Once MPLAB X is installed, launch and follow instructions to install MPLAB Harmony Configurator 3 (MHC3):
 - https://microchipdeveloper.com/harmony3:mhc-overview#install

After installing MHC3, the next step is to download MPLAB Harmony Framework. 
If MHC3 has been correctly installed, it should be accessible under **Tools > Embedded > MPLAB Harmony 3 Content Manager**
In the _Harmony Content Manager_ dialog box, set Framework Path to a suitable user directory (e.g. "C:\Users\gneidermeier\Microchip-MPLAB-Harmony"), and the remote URL for downloading should be set to Microchip-MPLAB-Harmony on github.

The Harmony Content Manager application should open and with items _mhc_, _devpacks_, and _csp_ selected for download. Click download for these items (requires acceptance checkbox for software license to continue download).

Demo apps should be available downloaded into _Microchip-MPLAB-Harmony_ directory. In MPLAB X, try file open project e.g. "C:\...\Microchip-MPLAB-Harmony\csp\apps\can\can_normal_operation_blocking\firmware" (select 'sam_e54_xpro.X' and Open Project)

Setting Device Firmware Pack
At this point, the 'can_demo_sam_e54_xpro' project should be open in MPLAB X IDE. However, it is possible that the DFP (Device Firmware Pack) loaded in the previous steps may actually be newer (and incompatible) with the DFP configured for the example project - the error message seen would be something like `load error: SAME54_DFP 3.0.27 is used in the configuration and it is not installed`

Follow the additional steps to install compatible DFP (Device Firmware Pack) version:

Right click "Project Properties -> Conf: [sam_e54_xpro]" ... under "Packs -> SAME54_DFP". My setup had SAME54_DFP v 3.1.43 installed. 

Close the Project Properties window, then open Tools -> Packs ... (Check for Updates) scroll down to _SAME54_DFP_, click *3.0.27 "Install"*

Once the 3.0.27 pack is downloaded and installed, it can be confirmed by right click project, choose Properties ... Packs->SAME54_DFP ... available DFPs should indicate 3.0.27 is selected.

At this point (if the SAM_E54 board is powered and connected to host PC) it should be possible to run/debug the firmware ... choose "Debug->Debug Project"









