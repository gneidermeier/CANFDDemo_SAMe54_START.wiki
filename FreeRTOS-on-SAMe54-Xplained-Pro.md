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
* ADD SOFTWARE COMPONENTS -> expand 'Middleware', expand 'Utilities', select 'STDIO Redirect' .. click 'Add component(s)' (TARGET_IO driver dependency automatically added)
* Click _gear_ icon on TARGET_IO component
* Under COMPONENT SETTINGS, change Instance to SERCOM2
* Change COMPONENT SIGNALS RX: TX: to PB24 & PB25 respectively
* Change Baud rate: to 115200
* Click enable GCLK3 to source the "Slow" clock to Target IO, and click _gear_ icon, set  source GCLK3 to XOSC32K and set division: to 1. Click close - output frequency of GCLK3 should be 32.768 kHz
* Click GENERATE PROJECT
* Click OK on Project Summary dialog

Try inserting a _printf()_ in the loop and check for output on terminal emulator:

```
int main(void)
{
	atmel_start_init();
	int dddd = 0;
	while (true) {
		printf("%x\r\n", dddd++);
		delay_ms(500);
		gpio_toggle_pin_level(LED0);
	}
}
```

If serial console output as expected, and also LED toggling every half second, then advise checkin to SCM (new files created by Atmel START configurator)


### Adding CAN (or add RTOS first?)

* First change GCLK2 source to emit 40Mhz to CAN ??????????????????

* Change COMPONENT SIGNALS RX: TX: to PB13 & PB12 respectively



### Adding FreeRTOS component
ADD SOFTWARE COMPONENTS ... expand 'Middleware', expand 'RTOS', select 'FreeRTOS V10.0.0' and click 'Add component(s)'
Click GENERATE PROJECT (no changes made to default component configuration)

In 'main.c' add code setup the RTOS task

```
#define TASK_LED_STACK_SIZE (108 / sizeof(portSTACK_TYPE))
#define TASK_LED_STACK_PRIORITY (tskIDLE_PRIORITY + 1)
static TaskHandle_t      xCreatedLedTask;

static void task_led(void *p)
{
	(void)p;
	for (;;) {
		gpio_toggle_pin_level(LED0);
		os_sleep(500);
	}
}

static void task_led_create(void)
{
	/* Create task to make led blink */
	if (xTaskCreate(task_led, "Led", TASK_LED_STACK_SIZE, NULL, TASK_LED_STACK_PRIORITY, &xCreatedLedTask) != pdPASS) {
		while (1) {
			;
		}
	}
}
```

Also in main.c, create the RTOS task and start the scheduler:

```
int main(void)
{
	atmel_start_init();

	task_led_create();
	vTaskStartScheduler();
```

Execution will block at _vTaskStartScheduler()_ so the infinite while() in _main()_ is superfluous.

### Adding support for CAN bus
Please check [CAN FD guide](CAN-Demo-on-SAMe54-Xplained-Pro) for more detail how to setup CAN-bus. 
Here I am going to show the CAN component added by Atmel START, and then use the RTOS to drive the periodic CAN transmission from the board.

ADD SOFTWARE COMPONENTS ... expand 'Drivers', select 'CAN' and click 'Add component(s)'
Click GENERATE PROJECT (no changes made to default component configuration)

Change:
Instance: to CAN1   ????????????????????????????????????????
CLOCKS CAN: change to "Generic clock generator 2"
Change COMPONENT SIGNALS RX: TX: to PB13 & PB12 respectively

Change Data Quality of Service" to "Sensitive latency"   ??????????????????????

Enable GCLK1, source from XOSC1, divide by 12 (1Mhz out)
Enable DPLL1, source from GCLK1, set LDRFP 0 and LDRIP 119, Reference Clock Selection 'GCLK clock reference'
Enable GCLK2, source from DPLL0, uncheck "Divide Selection:" and enter '3' in Generic Clcok Generator Enable:  (output to CAN should be at 40Mhz)
Click GENERATE PROJECT 



atmel_start_pins.h:
```
#define CAN_STDBY GPIO(GPIO_PORTC, 13)
```

driver_init.c:
```
// found in CANFD demo ... hmmm 

	// GPIO on PC13

	gpio_set_pin_level(CAN_STDBY,
	                   // <y> Initial level
	                   // <id> pad_initial_level
	                   // <false"> Low
	                   // <true"> High
	                   false);

	// Set pin direction to output
	gpio_set_pin_direction(CAN_STDBY, GPIO_DIRECTION_OUT);

	gpio_set_pin_function(CAN_STDBY, GPIO_PIN_FUNCTION_OFF);
```



