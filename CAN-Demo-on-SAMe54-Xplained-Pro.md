This guide has been created to help setup a demo of the [SAM E54 Xplained Pro](https://www.microchip.com/developmenttools/ProductDetails/ATSAME54-XPRO) eval board interfaced to CAN-bus. This tutorial may also serve as a very superficial introduction to [Atmel START](https://start.atmel.com/) web based graphical configuration tool.

[CAN](https://en.wikipedia.org/wiki/CAN_bus) is a "multi-master serial bus standard for connecting Electronic Control Units [ECUs]" - please refer to the linked Wikipedia article or other resource if not familiar with CAN-bus.

Requirements:
* SAM E54 Xplained Pro eval board
* Micro USB cable (not supplied with the board)
* Computer with [Atmel Studio](https://www.microchip.com/mplab/avr-support/atmel-studio-7) installed
* Terminal emulator program
* USB-CAN interface: we are using the [PEAK-System Technik PCAN-USB Adapter](https://phytools.com/products/pcan-usb-adapter-isolated)
* CAN-bus monitoring software: if using the PEAK PCAN-USB Adapter, please download [PcanView.exe](https://www.peak-system.com/produktcd/Tools/PCAN-View/PcanView.exe) (Windows standalone executable, no install required)
* Optional: [BUSMASTER](https://rbei-etas.github.io/busmaster/) an Open Source Software tool to Simulate, Analyze and Test data bus systems such as CAN - BUSMASTER is compatible with the PEAK PCAN-USB Adapter. 

### Setting up the SAMe54 Xplained eval board
* Connect board to PC with micro-USB cable connected to "DEBUG USB" on the board.
* Open a serial communication terminal emulator program and configure Virtual COM port to 115200-

### Installing the USB-CAN adapter
* Follow manufacturer instructions to install device driver software
* PEAK downloads can be obtained from the [Produkt CD](https://www.peak-system.com/produktcd/) web page
* Warning from manufacturer _**Do not use a USB extension cable to connect the PCANUSB adapter to the computer**_
* Also note warning **_Install the driver before you connect the adapter to the computer_** 

### Generating starter project
* Open [Atmel START web based graphical configuration tool ](https://start.atmel.com/) and choose "BROWSE EXAMPLES"
* Filter by keyword e.g. "CAN FD", category "Communication" and/or Board: e.g. "SAM E54 Xplained Pro"
* Select "CAN FD Demo", Download Selected Example
* In Atmel Studio, "File | Import | Atmel Start Project" and select _CAN FD Demo.atzip_
* Build (F7) and Debug (F5) ... board seemingly does nothing - welcome to a non-working CAN-bus project!

### Fix DPLL clock config
The CAN Demo intends to set the CPU frequency at 120Mhz, and to drive the CAN module from GCLK2 at 40Mhz. DPLL0 to be driven from XOSC32K which theoretically result in DPLL0 output at ~120Mhz. However, START does not properly handle the setting of 'Loop Divider Ratio' (integer part == 3661, i.e. (32.768k * (3661 + 1) -> 120Mhz) and the configuration fails.

1) Choose "Project | Re-Configure Atmel Start Project" .. the "Atmel START" tab opens in Atmel Studio.
2) On the left side of the tab, choose CLOCKS from the three tabs to open the CLOCK CONFIGURATOR interface.
3) Click the checkbox in 'External Crystal Oscillator' to enable XOSC1.
4) Click the checkbox in 'Generic clock generator 1' to enable GCLK1.
5) Click _gear_ icon in 'Generic clock generator 1' to open CLOCK SETTINGS dialog and select XOSC1 as Generic clock generator 1 source.
6) In CLOCK SETTINGS dialog, enter 12 in Generic clock generator 1 division. Click Close (1 MHz should be indicated).
7) Click _gear_ icon in DPLL0 Configuration box, choose "Generic Clock Generator 1" as Reference Clock Source
8) In DPLL0 Configuration box, enter 0 in Loop Divider Ratio Fractional Part.
9) In DPLL0 Configuration box, enter 119 in Loop Divider Ratio Integer Part.
10) In DPLL0 Configuration box, set Reference Clock Selection to "GCLK clock reference". Click Close. DPLL0 should indicate 120 Mhz sourced to GCLK2. 
11) Click _gear_ icon in 'Generic clock generator 2' to open GENERIC CLOCK GENERATOR 2 CONFIGURATION. Source should be set to DPLL0.
12) In GCLK2 Configuration, uncheck "Divide Selection", and set Generic clock generator 2 division to 3. Click close. GCLK2 should indicate 40MHz sourced to CAN (see image below).
13) Click GENERATE PROJECT. Project Summary dialog advises that a few files would be overwritten (this is OK right now but be aware that of the possibility of overwriting files you have locally modified). Click OK.

![Clock Configurator](images/clockconfigurator.png)


### Connecting the CAN-bus
A minimal CAN-bus topology consists of a pair of signal wires (CAN-high and CAN-low), with each end of the physical bus terminated by a 120ohm resistor. The SAMe54 xPlained board features a ATA6561 CAN transceiver with connection pads at PB12/PB13. CAN-L connected by white wire, CAN-H connected by red wire and 120ohm termination resistor soldered to the JST connector pins. The PC is connected by means of the PEAK USB-CAN adapter, with CAN-L soldered to pin-2 of female d-sub, CAN-H soldered to pin-7 of female d-sub, and 120 ohm termination resistor soldered across the pins. See images below 

![CAN-bus SAMe54](images/same54_can_term.png)
![CAN-bus PC USB](images/peak_can_term.png)

### Monitoring CAN-bus on PC
Please ensure that the CAN-USB adapter, device drivers, and CAN-bus monitoring software supported by your particular adapter hardware are installed. This tutorial assumes the use of PEAK USB-CAN adapter and PCAN-View monitoring software.

* Launch PCAN-View, be sure _PCAN-USB: Device_ indicated under Available PCAN hardware. 
* Leave default Bit rate 500k. Click OK.

CAN Demo should be running on e54 board. Option Menu should be showing in serial terminal program. With serial terminal window in focus, '**a**' key sends a standard CAN message with CAN-ID 469h. 
Each time the message with CAN-ID 469h is sent, the Cycle Time and Count should update indicating that PCAN-View successfully received the message sent from the SAMe54 board.

![PCAN-View receive](images/PCAN-View_rx.png)

### Installing a timer to implement a periodic message transmission 
Refer to CLOCK CONFIGURATOR diagram above.
1) Choose "Project | Re-Configure Atmel Start Project" .. the "Atmel START" tab opens in Atmel Studio
2) On DASHBOARD tab click **+** icon next to "Add software component" - OR - on CLOCK CONFIGURATOR  tab, click **+** icon next to COMPONENTS 
3) In ADD SOFTWARE COMPONENTS dialog, expand Drivers and scroll to Timers, click **+** icon, click "Add component(s)"
4) Click back to DASHBOARD tab, click _gear_ icon in TIMER_0 component that was just added.
5) Select TC0 in the Instance drop-down and under CLOCKS section select "Generic clock generator 0 (120 MHz) under the drop-down labeled TC: 
6) Still on DASHBOARD tab, under BASIC CONFIGURATION section set Prescaler: drop-down to "Divide by 1024" and length of one timer tick in uS should be 1000 (default)
7) Click GENERATE PROJECT. 

Add code to bring up the timer driver:
* In `main()`, prior to entering infinite _while()_ loop, add the invocation of the timer0 setup code i.e.:
 
```
	TIMER_0_example();

	while (1) {
```

`TIMER_0_example()` is found to be implemented in the generated file _driver_examples.c_ - the timer task callback functions can also be found there. Add a _printf_ to see the triggering of the timer callback on the terminal emulator: 

```
static void TIMER_0_task1_cb(const struct timer_task *const timer_task)
{
	printf(" hello TIMER_0_task1_cb\r\n");
}
```

Periodic transmission of CAN message on timer0 (task2) callback can be demonstrated by calling `CAN_0_example()` (also implemented in the generated file _driver_examples.c_)

```
static void TIMER_0_task2_cb(const struct timer_task *const timer_task)
{
	CAN_0_example();
}
```

The START example code configures the CAN device for FD/BR (flexible data rate and flexible bit rate) which is a relatively new feature add to CAN and not germane to this example - add the following to disable FD/BR functionality - paste the following prior to the infinite _while()_ in `main()`:

```
	/* Disable the FDOE and BRSE from register configuration */
	hri_can_set_CCCR_INIT_bit(CAN_0.dev.hw);
	while (hri_can_get_CCCR_INIT_bit(CAN_0.dev.hw) == 0)
			;
	hri_can_set_CCCR_CCE_bit(CAN_0.dev.hw);

	hri_can_clear_CCCR_FDOE_bit(CAN_0.dev.hw);
	hri_can_clear_CCCR_BRSE_bit(CAN_0.dev.hw);

	TIMER_0_example();
```

Try running the program now and confirm receipt of periodic CAN messages in PCANView (Cycle Time ~200mS and Count continuously incremented).


### Adding GPIO pin function (LED)
SAMe54 Xplained board provides one yellow user LED which can be driven by GPIO pin PC18. This pin is mapped to pin C of the onboard 'PDEC' connector. The LED can be toggled on the timer callback and in addition to seeing the blinking LED, the signal can be measured directly by connecting a scope to pin-C of the PDEC connector. Insert the code to setup the GPIO pin function prior to the infinite _while()_ in `main()`:

```
	// GPIO on PC18
	#define LED0 GPIO(GPIO_PORTC, 18)
	gpio_set_pin_level(LED0, true);

	// Set pin direction to output
	gpio_set_pin_direction(LED0, GPIO_DIRECTION_OUT);
	gpio_set_pin_function(LED0, GPIO_PIN_FUNCTION_OFF);

	/* Disable the FDOE and BRSE from register configuration */
```

Note: did not add the GPIO setup code for PC18 (LED) in `system_init()` - _driver_init.c_ would be overwritten if START is reconfigured)
 
Now add the line to toggle the pin in `TIMER_0_task1_cb()`:

```
static void TIMER_0_task1_cb(const struct timer_task *const timer_task)
{
//	printf("TIMER_0_task1_cb  %d\r\n", n++);
	gpio_toggle_pin_level(GPIO(GPIO_PORTC, 18));
}
```


Next:
# Testing SAMe54 CAN-bus receiver
In PCAN-View, open the New Transmit Message dialog box.
Enter the CAN message ID and up to 8 bytes of data. Set the cycle time to e.g. 1000mS. See image below.

![PCAN-View_tx](images/PCAN-View_tx.png)

Modify `CAN_0_rx_callback()` as shown below:

```
void CAN_0_rx_callback(struct can_async_descriptor *const descr)
{
	...
	can_async_read(descr, &msg);
	
	printf("%04X: %02X %02X %02X %02X %02X %02X %02X %02X\r\n", 
		msg.id, data[0], data[1], data[2], data[3], data[4], data[5], data[6], data[7]);
	return;
}
```

Verify on terminal emulator that the SAMe54 is receiving the message sent from PCAN-View. 


