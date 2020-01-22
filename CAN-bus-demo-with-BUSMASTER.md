[BUSMASTER](https://rbei-etas.github.io/busmaster/) an Open Source Software tool to Simulate, Analyze and Test data bus systems such as CAN. 

BUSMASTER is [compatible](https://github.com/rbei-etas/busmaster/wiki/Hardware-support) with the [PEAK-System Technik PCAN-USB Adapter](https://phytools.com/products/pcan-usb-adapter-isolated). The host environment for BUSMASTER is MS-Windows.

BUSMASTER is a useful addition to the low-cost CAN bus tool box. BUSMASTER provides some functionality not available in the free [PcanView.exe](https://www.peak-system.com/produktcd/Tools/PCAN-View/PcanView.exe) such as support for J1939, signal database, and node simulation. 

The current version of BUSMASTER at this time is 3.2.2.  Download it from [BUSMASTER home page](https://rbei-etas.github.io/busmaster/)

[PDF documentation](https://github.com/rbei-etas/busmaster-documents/blob/master/help.pdf)


Installation of GCC for node simulation
BUSMASTER node simulation provides a limited C development environment for node simulation. Instructions for installation of MinGW using TDM-GCC Installer are found in the Help file.

Download the [TDM-GCC Installer](http://sourceforge.net/projects/tdm-gcc/files/TDM-GCC%20Installer/Previous/1.1309.0/tdm-gcc-4.8.1.exe/download) from the SourceForge link. Be sure to follow the installation instructions exactly.

### Requirement
* Setup the eval board as per previous tutorial, running the board firmware with a periodic (e.g. 500mS) message transmitted
* Previous tutuorial used PCANView for quick confirmation that the board, PC CAN USB adapter, and CAN bus wiring are correct
* Disconnect or close PCANView if it is running, before starting BUSMASTER

### Starting BUSMASTER
* Device driver for CAN adapter must first be [installed](https://github.com/gneidermeier/CANFDDemo_SAMe54_START/wiki/CAN-bus-demo-on-SAMe54-Xplained-Pro#installing-the-usb-can-adapter)
* Click the ribbon tab for _CAN_ and expand _Driver Selection_ - if the adapter driver is installed then the selection should be available under the drop-down menu e.g. _PEAK USB_
* Click _Channel Configuration_ on the _CAN_ ribbon to open the _Hardware Selection_ dialog
* If BUSMASTER has not yet been configured but the CAN adapter driver is recognized, the PCAN-USB Driver should show up in the _Available CAN hardware_ pane. Click the _>>_ button to set the adapter as the _Configured CAN Harware_
* This example will use bit-rate of 500 kbps - enter 500000 in the _BaudRate_ box (setting of timing registers will be set automatically based on the chosen bit rate)
* Click _Connect_ button on _CAN_ ribbon - messages sent from eval board should show as Rx messages in BUSMASTER Message Window.


### Transmit Window


### Node Simulation






