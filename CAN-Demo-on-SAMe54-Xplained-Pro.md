Welcome to the CANFDDemo_SAMe54_START wiki!

Setting up the board
Connect board to PC with micro-USB cable connected to "DEBUG USB" on the board.
Open a serial communication terminal emulator program and set the vcom port, configure serial to 115200-

Generating starter project
https://start.atmel.com/#
"BROWSE EXAMPLES"
Filter by keyword e.g. "CAN FD", category "Communication" and/or Board: e.g. "SAM E54 Xplained Pro"
Select "CAN FD Demo", Download Selected Example

In Atmel Studio, "File | Import | Atmel Start Project" and select "CAN FD Demo.atzip"

Build (F7) and debug (F5) ... board seemingly does nothing - welcome to a non-working CAN-bus project!

Choose "Project | Re-Configure Atmel Start Project" .. the "Atmel START" tab opens in Atmel Studio.
On the left side of screen, choose "CLOCKS" from the three tabs to open the CLOCK CONFIGURATOR interface.

The CAN Demo intends to set the CPU frequency at 120Mhz, and to drive the CAN module from GCLK2 at 40Mhz. DPLL0 seems to be driven from XOSC32K which theoretically result in DPLL0 output at ~120Mhz. However, START does not properly handle the setting of 'Loop Divider Ratio' (integer part == 3661, i.e. (32.768k * (3661 + 1) -> 120Mhz) and the configuration fails.


1) Click the checkbox in 'External Crystal Oscillator' to enable XOSC1.
2) Click the checkbox in 'Generic clock generator 1' to enable GCLK1.
3) Click "gear" in 'Generic clock generator 1' and select XOSC1 as Generic clock generator 1 source.
4) In 'Generic clock generator 1, enter 12 in Generic clock generator 1 division. Click Close.
5) Click "gear" in DPLL0 Configuration box, choose "Generic Clock Generator 1" as Reference Clock Source
6) In DPLL0 Configuration box, enter 0 in Loop Divider Ratio Fractional Part.
7) In DPLL0 Configuration box, enter 119 in Loop Divider Ratio Integer Part.
8) In DPLL0 Configuration box, set Reference Clock Selection to "GCLK clock reference". Click Close. DPLL0 should indicate ~120 Mhz (see image below).
9) Click "GENERATE PROJECT". Project Summary dialog advises that a few files would be overwritten (this is OK right now but on future projects, possible that regenerating the project could overwrite files you have locally modified). Click OK.

![Clock Configurator](images/clockconfigurator.png)


