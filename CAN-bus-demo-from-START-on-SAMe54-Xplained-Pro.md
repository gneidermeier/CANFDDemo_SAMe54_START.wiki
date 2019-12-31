This guide covers a basic demonstration of the [SAM E54 Xplained Pro](https://www.microchip.com/developmenttools/ProductDetails/ATSAME54-XPRO) eval board. 

Our purpose for evaluating the SAMe54 is specifically to garner expertise with CAN-bus communication. [CAN](https://en.wikipedia.org/wiki/CAN_bus) is a "multi-master serial bus standard for connecting Electronic Control Units [ECUs]" - please refer to the cited article or other resource if not familiar with CAN-bus.

In this guide, the [Atmel START](https://start.atmel.com/) web based graphical configuration tool is used to generate a simple template project (LED Flasher demo). The example will be modified to demonstrate communication between the eval board and a PC over the CAN-bus. 

Requirements (see setup instructions on previous page):
* SAM E54 Xplained Pro eval board 

### Generating and importing starter project into Atmel Studio
* Open [Atmel START web based graphical configuration tool ](https://start.atmel.com/) and click **BROWSE EXAMPLES**
* Filter by _Category:_ (e.g. **I/O**) and/or _Board:_ (e.g. **SAM E54 Xplained Pro**)
* Select _LED flasher_ and click **Download Selected Example**
* In Atmel Studio, [File | Import | Atmel Start Project] and select the downloaded project bundle _LED flasher.atzip_
* Build (F7) and Debug (F5)


### Configure clocks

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


### Installing a timer to execute periodic task 

The LED Flasher example should be working on the SAMe54 with no additional modification, flashing the onboard LED at a definite interval. This is done in the background task (_while()_) and as such, is adequate for the example. However, the timing is established by looping over delay_ms(), which may not be especially robust. An instance of the SAMe54 timer peripheral can be added easily to provide a more stable timing reference for periodic task execution.

* Choose "Project | Re-Configure Atmel Start Project"
* On DASHBOARD tab click **Add software component** - OR - on CLOCK CONFIGURATOR  tab, click **+** icon next to COMPONENTS 
* In ADD SOFTWARE COMPONENTS dialog, expand **Drivers**, select **Timer**, click **Add component(s)**
* On DASHBOARD tab, click **_gear_** icon in _TIMER_0_ component that was just added
* Under COMPONENT SETTINGS open the **Instance** drop-down menu and Select **TC0** 
* Under CLOCKS open the **TC** drop-down menu and select **Generic clock generator 0** 
* Still on DASHBOARD tab, under BASIC CONFIGURATION section set _Prescaler_ drop-down menu to **Divide by 1024** and timer tick in uS should be 1000 (default)
* Click **GENERATE PROJECT** 

Insert the timer driver initialization in `main()`, prior to entering infinite _while()_ loop - add the invocation of `TIMER_0_example()` i.e.:
 
```
TIMER_0_example(); // initialize timer peripheral

int main(void)
{
	atmel_start_init();

	while (true) {
		delay_ms(500);
//		gpio_toggle_pin_level(LED0); // remove me
	}
}
```

Note the removal of the LED toggle of the flasher example - open the generated file _driver_examples.c_ and insert a copy of the one line that toggles the LED into the timer task callback function: 

```
static void TIMER_0_task1_cb(const struct timer_task *const timer_task)
{
		gpio_toggle_pin_level(LED0);
}
```

The LED should be seen toggling at a rate consistent with the assigned `TIMER_0_task1.interval` e.g. 100mS. The initialization of the timer peripheral in _TIMER_0_example()_ created an additional timer task callback which will be used later in the tutorial.

```
static void TIMER_0_task2_cb(const struct timer_task *const timer_task)
{
	// do something here
}
```


### Add serial port output

It is quite useful to monitor the application by sending printf() to a terminal. 

From Atmel START window, adding the Target IO component:

* In _Atmel START_, switch to _DASHBOARD_ tab, click **Add software component**
* Expand **Middleware**, expand **Utilities**, select **STDIO Redirect**, click **Add component(s)** (_TARGET_IO_ driver dependency automatically added)
* Click **_gear_** icon on _TARGET_IO_ component
* Change _COMPONENT SIGNALS_ set _RX_ and _TX_ to **PB24** and **PB25** respectively
* Under _COMPONENT SETTINGS_, set _Instance_ to **SERCOM2**
* Change _Baud rate_ to **115200**
* Click on **CLOCKS** tab, then click enable on _Generic clock generator 3_ (GCLK3)
* On _CLOCKS_ tab, click enable on _32KHz External Crystal_ (XOSC32K)
* On _GCLK3_, and click **_gear_** icon, set source of _GCLK3_ to **XOSC32K** and set _generic clock generator 3 division_ to **1**
* Click close - output frequency of GCLK3 should be 32.768 kHz, thus sourcing the _Slow_ clock to _TARGET_IO_ component
* Click **GENERATE PROJECT** (WARNING files modified will be overwritten), then **OK** on _Project Summary_ dialog

Timer callback with terminal output:

```
static void TIMER_0_task2_cb(const struct timer_task *const timer_task)
{
	static ddd;
	printf("TIMER_0_task2_cb  %X\r\n", ddd++);
}
``` 


### Adding CAN peripheral

A CAN-bus peripheral driver component is available to be added by Atmel START. An RTOS task can be used to demonstrate transmission of a series of CAN messages from the SAMe54.

The CAN component configuration to be used will require a 40 MHz clock source. In the clock setup section above, DPLL0 component was added and configured to provide such a clock reference, but it must be further adjusted to provide 40 MHz to the CAN component. 

Set up clock source
* Change to CLOCKS tab of Atmel START, click enable checkbox in _Generic clock generator 2_ source (GCLK2)
* Click the **_gear_** icon on _GCLK2_ source
* In _CLOCK SETTINGS_, change _Generic clock generator 2 source_ to **DPLL0**
* Uncheck **Divide Selection**, check **Output Enable**
* In _Generic clock generator 2 division_ enter  **3** 
* Click *Close* on the _CLOCK SETTINGS_ dialog (CAN_0 component label should indicate output frequency of 40 MHz)

Add CAN driver component
* In _Atmel START_, switch to _DASHBOARD_ tab, click **Add software component**
* In **ADD SOFTWARE COMPONENTS** dialog, expand **Drivers**, select **CAN** and click **Add component(s)**
* Click the **_gear_** icon on _CAN_0_ component 
* Under _CLOCKS_ set _CAN_ to **_Generic clock generator 2_**
* Under _COMPONENT SIGNALS_ set _RX_ and _TX_ to pins **PB13** & **PB12** respectively
* Driver _Instance_ should indicate **CAN1**
* Under _NORMAL BIT TIMING AND PRESCALER_, enter the values **1**, **59**, **20**, **15** for _BRP_, _time segment before_, _time segment after_ and _Synchronization Jump Width_ respectively
* Click **GENERATE PROJECT** (WARNING files modified will be overwritten)

NOTE: BIT TIMINGs were copied from "CAN FD Example" and does not justify the actual timing register values being used.

A little more Copy-and-paste programming should have the CAN-bus working on the SAMe54 and should be possible to transmit CAN message from SAMe54 board.

Add the following GPIO pin definition to _atmel_start_pins.h_:

```
#define CAN_STDBY GPIO(GPIO_PORTC, 13)
```

Add the GPIO pin setup into `system_init()` in _driver_init.c_:
```
void system_init(void)
{
	init_mcu();

	gpio_set_pin_level(CAN_STDBY, false);

	// Set pin direction to output
	gpio_set_pin_direction(CAN_STDBY, GPIO_DIRECTION_OUT);
	gpio_set_pin_function(CAN_STDBY, GPIO_PIN_FUNCTION_OFF);
```

Finally, add a periodic message generation to a timer callback e.g.:

```
static void TIMER_0_task2_cb(const struct timer_task *const timer_task)
{
	CAN_0_example();
}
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
