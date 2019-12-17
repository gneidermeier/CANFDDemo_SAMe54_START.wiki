Welcome to the CANFDDemo_SAMe54_START wiki!

### Setting up the board
Connect board to PC with micro-USB cable connected to "DEBUG USB" on the board.
Open a serial communication terminal emulator program and configure Virtual COM port to 115200-

### Setting up the USB-CAN interface
* Follow manufacturer instructions to install device driver software
* PEAK downloads can be obtained from the [Produkt CD](https://www.peak-system.com/produktcd/) web page
* Warning from manufacturer _**Do not use a USB extension cable to connect the PCANUSB adapter to the computer**_
* Also note warning **_Install the driver before you connect the adapter to the computer_** 

### Setting up starter project
* Open [Atmel START web based graphical configuration tool ](https://start.atmel.com/) and choose "BROWSE EXAMPLES"
* Filter by keyword e.g. "CAN FD", category "Communication" and/or Board: e.g. "SAM E54 Xplained Pro"
* Select "CAN FD Demo", Download Selected Example
* In Atmel Studio, "File | Import | Atmel Start Project" and select _CAN FD Demo.atzip_
* Build (F7) and Debug (F5) ... board seemingly does nothing - welcome to a non-working CAN-bus project!
* Choose "Project | Re-Configure Atmel Start Project" .. the "Atmel START" tab opens in Atmel Studio.
* On the left side of screen, choose CLOCKS from the three tabs to open the CLOCK CONFIGURATOR interface.
* The CAN Demo intends to set the CPU frequency at 120Mhz, and to drive the CAN module from GCLK2 at 40Mhz. DPLL0 to be driven from XOSC32K which theoretically result in DPLL0 output at ~120Mhz. However, START does not properly handle the setting of 'Loop Divider Ratio' (integer part == 3661, i.e. (32.768k * (3661 + 1) -> 120Mhz) and the configuration fails.

### Fix DPLL clock config
1) Click the checkbox in 'External Crystal Oscillator' to enable XOSC1.
2) Click the checkbox in 'Generic clock generator 1' to enable GCLK1.
3) Click _gear_ icon in 'Generic clock generator 1' and select XOSC1 as Generic clock generator 1 source.
4) In 'Generic clock generator 1, enter 12 in Generic clock generator 1 division. Click Close.
5) Click _gear_ icon in DPLL0 Configuration box, choose "Generic Clock Generator 1" as Reference Clock Source
6) In DPLL0 Configuration box, enter 0 in Loop Divider Ratio Fractional Part.
7) In DPLL0 Configuration box, enter 119 in Loop Divider Ratio Integer Part.
8) In DPLL0 Configuration box, set Reference Clock Selection to "GCLK clock reference". Click Close. DPLL0 should indicate ~120 Mhz (see image below).
9) Click GENERATE PROJECT. Project Summary dialog advises that a few files would be overwritten (this is OK right now but be aware that of the possibility of overwriting files you have locally modified). Click OK.

![Clock Configurator](images/clockconfigurator.png)


### Setting up CAN-bus
Requires PC with CAN-bus hardware adapter and suitable communication software.
 
A minimal CAN-bus topology consists of a pair of signal wires (CAN-high and CAN-low), with each end of the physical bus terminated by a 120ohm resistor. The SAMe54 xPlained board features a ATA6561 CAN transceiver with connection pads at PB12/PB13. CAN-L connected by white wire, CAN-H connected by red wire and 120ohm termination resistor soldered to the JST connector pins. The PC is connected by means of the PEAK USB-CAN adapter, with CAN-L soldered to pin-2 of female d-sub, CAN-H soldered to pin-7 of female d-sub, and 120 ohm termination resistor soldered across the pins. See images below 

![CAN-bus SAMe54](images/same54_can_term.png)
![CAN-bus PC USB](images/peak_can_term.png)

### Setup CAN-bus monitoring on PC
* Download [PcanView.exe](https://www.peak-system.com/produktcd/Tools/PCAN-View/PcanView.exe) (Windows standalone executable, no install required) 
* Install PEAK drivers
* Launch PCAN-View, be sure _PCAN-USB: Device_ indicated under Available PCAN hardware. Leave default Bit rate 500k. Click OK.
* CAN Demo should be running on e54 board. Option Menu should be showing in serial terminal program. With serial terminal window in focus, 'a' key sends a standard can message with standard ID 0x469. 

Each time the message with CAN-ID 469h is sent, the Cycle Time and Count should update indicating that PCAN-View successfully received the message sent from the SAMe54 board.

![PCAN-View receive](images/PCAN-View_rx.png)




Reference:
[SAM E54 Xplained Pro User's Guide](http://ww1.microchip.com/downloads/en/devicedoc/70005321a.pdf)
