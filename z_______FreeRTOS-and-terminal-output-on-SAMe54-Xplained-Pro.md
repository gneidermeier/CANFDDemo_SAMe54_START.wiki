
* Use CPU 12Mhz of default projct
* Add CAN module ... intend 500k
* 12Mhz / 500k = 24
* So 1 tBIT @ 500k could be realized by 24 CPU clocks, i.e. can use tQ == tCPU 
* 24 is a good number of tQ  (fits the range of programmability provided by the CAN registers)
* Use 75% ... 
*             NTSEG2 = 6
*             NTSEG1 = 24 - 6 - 1 = 17 
*  | 1 | 17   | 6  |    ... showing  SynSeg 1, and PropSeg+Tseg1 == 17
* values in _hpl_can_config.h_ are as calculated (input to registers decrement 1 ('one more than the programmed value is used')


This guide will demonstrate FreeRTOS on SAMe54 Xplained Pro eval board. This tutorial may also serve as a very superficial introduction to [Atmel START](https://start.atmel.com/) web based graphical configuration tool.

Requirements:
* SAM E54 Xplained Pro eval board
* Micro USB cable (not supplied with the board)
* Computer with [Atmel Studio](https://www.microchip.com/mplab/avr-support/atmel-studio-7) installed
* Terminal emulator program installed on development computer

### Generating starter project
* Open [Atmel START web based graphical configuration tool ](https://start.atmel.com/) and choose "BROWSE EXAMPLES"
* Filter by category "I/O" and/or Board: e.g. "SAM E54 Xplained Pro"
* Select "LED flash", Download Selected Example
* In Atmel Studio, "File | Import | Atmel Start Project" and select _LED flasher.atzip_
* Build (F7) and Debug (F5)



### Reconfigure main clock for 120Mhz
Based on clock setup in DAC Example using Timer Event and DMA

Enable XOSC32K, DPLL0 and GCLK3
XOSCK32K enable 32KHz Output Enable  and Crystal connected XIN32/XOUT32 Enable
GCLK3 Clock Source XOSC32K, output should be at 32.768kHz
Enable GCLK1, source from XOSC1, division 12 (output 1 MHz)

DPLL0 Clock Source XOSC32K, LDRFP=1, LDRIP = 3661, check Lock Bypass .. output to be 119.997 MHz
^H^H^H^
DPLL0 Clock Source GCLK1, LDRFP=0, LDRIP = 119  (output 120 MHz)

Change main clock GCLK0 source to DPLL0 such that CPU clock = 120 MHz


### adding FreeRTOS v10.0



### Adding Target IO component   ..... NG?
* ADD SOFTWARE COMPONENTS -> expand 'Middleware', expand 'Utilities', select 'STDIO Redirect' .. click 'Add component(s)' (TARGET_IO driver dependency automatically added)
* Click _gear_ icon on TARGET_IO component
* Change COMPONENT SIGNALS RX: TX: to PB24 & PB25 respectively
* Under COMPONENT SETTINGS, change Instance to SERCOM2
* Change Baud rate: to 115200

* Enable GCLK3 as source of "Slow" clock to Target IO (32768 Hz), and click _gear_ icon, set  source GCLK3 to XOSC32K and set division: to 1. Click close - output frequency of GCLK3 should be 32.768 kHz
* Click GENERATE PROJECT
* Click OK on Project Summary dialog

Try inserting call to example TARGET_IO function in the body of the RTOS task, check for output on terminal emulator:

```
static void task_led(void *p)
{
	static int ddd;
	(void)p;
	for (;;) {
		gpio_toggle_pin_level(LED0);
		os_sleep(200);
		TARGET_IO_example();
	}
}
```

Modify TARGET_IO_example() 

```
void TARGET_IO_example(void)
{
	struct io_descriptor *io;
	usart_sync_get_io_descriptor(&TARGET_IO, &io);
	usart_sync_enable(&TARGET_IO);

	static char ccc = '0';
	ccc =  ++ccc <= '9' ? ccc : '0';
	io_write(io, &ccc, 1);
	io_write(io, (uint8_t *)"Hello World!", 12);
	io_write(io, (uint8_t *)"\r", 1);	
	io_write(io, (uint8_t *)"\n", 1);
}
```

Verify LED toggle every 200 mS (or whatever the length of _os_sleep() happens to be set at) and verify the message display on serial terminal.


