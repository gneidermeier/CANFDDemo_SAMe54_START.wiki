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

### Adding Target IO component
ADD SOFTWARE COMPONENTS -> STDIO Redirect .. click 'Add component(s)' (TARGET_IO driver dependency automatically added)
Change Instance: SERCOM0 to SERCOM2
Change COMPONENT SIGNALS RX: TX: to PB24 & PB25 respectively
Change Baud rate: to 115200
Click GENERATE PROJECT

Threatens to overwrite main.c (this is why new project should be backed up or ideally under SCM)

Try inserting a _printf()_ in the loop and check for output on terminal emulator:

```
int main(void)
{
	atmel_start_init();
	int dddd;
	while (true) {
		printf("%x\r\n", dddd++);
		delay_ms(500);
		gpio_toggle_pin_level(LED0);
	}
}
```
If serial console output as expected, and also LED toggling every half second, then advise checkin to SCM (new files created by Atmel START configurator.

### Adding FreeRTOS component
ADD SOFTWARE COMPONENTS ... expand 'Middleware', expand 'RTOS', select 'FreeRTOS V10.0.0' and click 'Add component(s)'
Click GENERATE PROJECT (no changes made to default component configuration)



