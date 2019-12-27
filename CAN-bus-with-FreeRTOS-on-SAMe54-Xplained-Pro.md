This guide covers a basic demonstration of the SAMe54 Xplained Pro eval board. This tutorial may also serve as a very superficial introduction to [Atmel START](https://start.atmel.com/) web based graphical configuration tool.

Requirements:
* _SAM E54 Xplained Pro_ eval board
* Micro USB cable (not supplied with the board)
* Computer with [Atmel Studio](https://www.microchip.com/mplab/avr-support/atmel-studio-7) installed
* Terminal emulator program installed on development computer

### Generating starter project
* Open [Atmel START web based graphical configuration tool ](https://start.atmel.com/) and click **BROWSE EXAMPLES**
* Filter by _Category:_ (e.g. **I/O**) and/or _Board:_ (e.g. **SAM E54 Xplained Pro**)
* Select _LED flasher_ and click **Download Selected Example**
* In Atmel Studio, [File | Import | Atmel Start Project] and select the downloaded project bundle _LED flasher.atzip_
* Build (F7) and Debug (F5)


### Adding _FreeRTOS_ component
After importing the tutorial project into Atmel Studio, the _Atmel START_ configuration tool is available in the Studio IDE. 
* Open **[ Project | Update Atmel Start Project from Start file ]**
* On the _DASHBOARD_ tab, click **Add software component**
* In **ADD SOFTWARE COMPONENTS** dialog, expand **Middleware**, expand **RTOS**, select **FreeRTOS V10.0.0** and click **Add component(s)**
* Click **GENERATE PROJECT**

In _main.c_ add code to implement a _FreeRTOS_ RTOS task:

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

Also in _main.c_, add code in `main()` to create the RTOS task and start the _FreeRTOS_ scheduler:

```
int main(void)
{
	atmel_start_init();

	task_led_create();
	vTaskStartScheduler();
```

In `main()`, execution will block at `vTaskStartScheduler()` - the code following that call is  superfluous and has been removed from the example.


### Reconfigure clocks

_Digital Phase Locked Loop_ (**DPLL**) component is essential for generating higher clock rate to the CPU, as well as various peripherals such as CAN bus which might require custom clock timing from a stable source.

* In Atmel Studio open the _Atmel START_ configuration tool from **[ Project | Update Atmel Start Project from Start file ]** and select the **CLOCKS** tab
* Click the checkbox in _Generic clock generator 1_ (_GCLK1_).
* Click the **_gear_** icon on GCLK1 component - in the _CLOCK SETTINGS_ dialog set _Generic clock generator 1 source_ to _XOSC1_
* In the _CLOCK SETTINGS_ dialog, the _Generic clock generator 1 division_ should be changed to 12.
* Click *Close* on the _CLOCK SETTINGS_ dialog (GCLK1 component label should indicate output frequency of 1 MHz)
* On the _CLOCKS_ tab, click the checkbox in _Digital Phase Locked Loop_ (_DPLL0_).
* Click the **_gear_** icon on DPLL0 component - in the _CLOCK SETTINGS_ dialog set _Reference Clock Source_ to _Generic clock generator 1_
* In the _CLOCK SETTINGS_ dialog, set _Loop Divider Ratio Fractional Part_ to 0
* Set _Loop Divider Ratio Integer Part_ to 119
* Set _Reference Clock Selection_ to _GCLK clock reference_
* Click *Close* on the _CLOCK SETTINGS_ dialog (DPLL0 component label should indicate output frequency of 120 MHz)

With the DPLL configured, CPU frequency can be increased to 120 MHz:
* Click the **_gear_** icon on _Generic clock generator 0_ component - in the _CLOCK SETTINGS_ dialog, set _Generic clock generator 0 source_ to _Digital Phase Locked Loop (DPLL0)_
* Click *Close* on the _CLOCK SETTINGS_ dialog (GCLK0 component label should indicate output frequency of 120 MHz)
* Click *GENERATE PROJECT*, click *OK* on Project Summary to accept the changes.

At this point, should be possible to compile/debug/run the project and observe LED0 flashing steadily - frequency of toggling LED0 can be changed faster or slower merely by adjusting parameter passed to `os_sleep()` e.g. 
```
static void task_led(void *p)
{
	(void)p;
	for (;;) {
		gpio_toggle_pin_level(LED0);
		os_sleep(100);
	}
}
```


### Adding CAN component
A CAN-bus peripheral driver component is available to be added by Atmel START. An RTOS task can be used to demonstrate transmission of a series of CAN messages from the SAMe54.

The CAN component configuration to be used will require a 40 MHz clock source. In the previous section, DPLL0 component was added and configured to provide such a clock reference, but it must be further divided down to provide 40 MHz to the CAN component. 

Set up clock source for CAN component
* Change to CLOCKS tab of Atmel START, click enable checkbox in _Generic clock generator 2_ source (GCLK2)
* Click the **_gear_** icon on _GCLK2_ source
* In _CLOCK SETTINGS_, change _Generic clock generator 2 source_ to **DPLL0**
* Uncheck _Divide Selection_, check _Output Enable_
* In _Generic clock generator 2 division_ enter  **3** 
* Click *Close* on the _CLOCK SETTINGS_ dialog (CAN_0 component label should indicate output frequency of 40 MHz)

Add CAN component
* In _Atmel START_, switch to _DASHBOARD_ tab, click **Add software component**
* In **ADD SOFTWARE COMPONENTS** dialog, expand **Drivers**, select **CAN** and click **Add component(s)**
* Click the **_gear_** icon on _CAN_0_ component 
* Under _CLOCKS_ set _CAN_ to **_Generic clock generator 2_**
* Under _COMPONENT SIGNALS_ set _RX_ and _TX_ to pins **PB13** & **PB12** respectively
* Driver _Instance_ should indicate **CAN1**
* Under _NORMAL BIT TIMING AND PRESCALER_, enter the values **1**, **59**, **20**, **15** for _BRP_, _time segment before_, _time segment after_ and _Synchronization Jump Width_ respectively
* Click **GENERATE PROJECT** (WARNING files modified will be overwritten)

NOTE: BIT TIMINGs were copied from "CAN FD Example" and does not justify the actual timing register values being used.

A little more Copy-and-paste programming should have the CAN-bus completely working on the SAMe54 and should be possible to transmit CAN message from SAMe54 board.

Add the following GPIO pin definition to _atmel_start_pins.h_:
```
#define CAN_STDBY GPIO(GPIO_PORTC, 13)
```

Add the pin configuration to _driver_init.c_:
```
	gpio_set_pin_level(CAN_STDBY, false);

	// Set pin direction to output
	gpio_set_pin_direction(CAN_STDBY, GPIO_DIRECTION_OUT);
	gpio_set_pin_function(CAN_STDBY, GPIO_PIN_FUNCTION_OFF);
```

Please see the accompanying [CAN FD guide](CAN-Demo-on-SAMe54-Xplained-Pro) for more detail how to setup CAN-bus and monitoring tool. 

### Monitoring CAN-bus on SAMe54
This part of the guide will setup the demo project on SAMe54 board to receive message from the CAN-bus. 

From Atmel START window, adding the Target IO component:

* In _Atmel START_, switch to _DASHBOARD_ tab, click **Add software component**
* Expand **Middleware**, expand **Utilities**, select **STDIO Redirect**, click **Add component(s)** (_TARGET_IO_ driver dependency automatically added)
* Click **_gear_** icon on _TARGET_IO_ component
* Change _COMPONENT SIGNALS_ set _RX_ and _TX_ to **PB24** and **PB25** respectively
* Under _COMPONENT SETTINGS_, set _Instance_ to **SERCOM2**
* Change _Baud rate_ to **115200**
* Switching over to the _CLOCKS_ tab, click enable on _Generic clock generator 3_ (GCLK3)
* On _GCLK3_, and click **_gear_** icon, set source of _GCLK3_ to **XOSC32K** and set _generic clock generator 3 division_ to **1**
* Click close - output frequency of GCLK3 should be 32.768 kHz, thus sourcing the _Slow_ clock to _TARGET_IO_ component
* Click **GENERATE PROJECT** (WARNING files modified will be overwritten), then **OK** on _Project Summary_ dialog

Finally, the `CAN_0_rx_callback()` can be modified to show received CAN messages in the terminal window:

```
void CAN_0_rx_callback(struct can_async_descriptor *const descr)
{
...
	can_async_read(descr, &msg);


	struct io_descriptor *io;
	usart_sync_get_io_descriptor(&TARGET_IO, &io);
	usart_sync_enable(&TARGET_IO);

	static char ccc = '0';
	ccc =  ++ccc <= '9' ? ccc : '0';
	io_write(io, &ccc, 1);
	io_write(io, (uint8_t *)msg.data, strlen(msg.data));
	io_write(io, (uint8_t *)"\r", 1);	
	io_write(io, (uint8_t *)"\n", 1);

	return;
}
```

### Generating test messages from _PCANView_

Please see the accompanying [CAN FD guide](CAN-Demo-on-SAMe54-Xplained-Pro) for more detail how to setup CAN-bus and monitoring tool to generate test messages onto CAN-bus from PCANView monitoring tool. 

