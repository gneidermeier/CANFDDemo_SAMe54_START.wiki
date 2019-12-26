This guide covers a basic demonstration of the SAMe54 Xplained Pro eval board. This tutorial may also serve as a very superficial introduction to [Atmel START](https://start.atmel.com/) web based graphical configuration tool.

Requirements:
* SAM E54 Xplained Pro eval board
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
* Open **[ Project | Update Atmel Start Project from Start file ]**.
* On the _DASHBOARD_ tab, click **ADD SOFTWARE COMPONENTS**
* In **ADD SOFTWARE COMPONENTS** dialog, expand **Middleware**, expand **RTOS**, select **FreeRTOS V10.0.0** and click **Add component(s)**
* Back on the _DASHBOARD_ tab, click **GENERATE PROJECT**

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

Also in _main.c_, add code in <main()> to create the RTOS task and start the _FreeRTOS_ scheduler:

```
int main(void)
{
	atmel_start_init();

	task_led_create();
	vTaskStartScheduler();
```

In `main()`, execution will block at `vTaskStartScheduler()` - the code following that call is  superfluous and has been removed from the example.


### Reconfigure clocks
DPLL0 component is essential for configuring higher clock rate to the CPU, as well as various peripherals such as CAN bus which might require custom clock timing from a stable source.
* In Atmel Studio open the _Atmel START_ configuration tool from **[ Project | Update Atmel Start Project from Start file ]**.
* Select the _CLOCKS_ tab, click the checkbox in _Generic clock generator 1_ (_GCLK1_).
* Click the **_gear_** icon on GCLK1 component - in the _CLOCK SETTINGS_ dialog set _Generic clock generator 1 source_ to _XOSC1_
* In the _CLOCK SETTINGS_ dialog, the _Generic clock generator 1 division_ should be changed to 12.
* Click *Close* on the _CLOCK SETTINGS_ dialog (GCLK1 component label should indicate output frequency of 1 MHz)
* On the _CLOCKS_ tab, click the checkbox in _Digital Phase Locked Loop_ (_DPLL0_).
* Click the **_gear_** icon on DPLL0 component - in the _CLOCK SETTINGS_ dialog set _Reference Clock Source_ to _Generic clock generator 1_
* In the _CLOCK SETTINGS_ dialog, set _Loop Divider Ratio Fractional Part_ to 0
* Set _Loop Divider Ratio Integer Part_ to 119
* Set _Reference Clock Selection_ to _GCLK clock reference_
* Click *Close* on the _CLOCK SETTINGS_ dialog (DPLL0 component label should indicate output frequency of 120 MHz)

Change the CPU frequency to 120 MHz:
* Click the **_gear_** icon on _Generic clock generator 0_ component - in the _CLOCK SETTINGS_ dialog, set _Generic clock generator 0 source_ to _Digital Phase Locked Loop (DPLL0)_
* Click *Close* on the _CLOCK SETTINGS_ dialog (GCLK0 component label should indicate output frequency of 120 MHz)
* Click *GENERATE PROJECT*, click *OK* on Project Summary to accept the changes.

### Adding support for CAN bus
Pre-req: Clock Configurator setup with DPLL0 output 120 MHz
Please check [CAN FD guide](CAN-Demo-on-SAMe54-Xplained-Pro) for more detail how to setup CAN-bus. 
Here I am going to show the CAN component added by Atmel START, and then use a RTOS task to drive the periodic CAN transmission from the SAMe54.

ADD SOFTWARE COMPONENTS ... expand **Drivers**, select **CAN** and click **Add component(s)**

CLOCKS tab: Enable GCLK2, configure uncheck **Divide Selection**, set Generic clock generator 2 division (3) (output 40 MHz)

CAN_0 configuration Change:

CLOCKS CAN:  _Generic clock generator 2_
Change COMPONENT SIGNALS RX: TX: to PB13 & PB12 respectively
Instance:  CAN1
NORMAL BIT TIMING: 1 59 20 15

RX FIFO CONFIGURATION change to _overwrite mode_


Copied BIT TIMINGs from "CAN FD Example", presently no insight into the timing register values.

Enable GCLK1, source from XOSC1, divide by 12 (1Mhz out)
Enable DPLL1, source from GCLK1, set LDRFP 0 and LDRIP 119, Reference Clock Selection 'GCLK clock reference'
Enable GCLK2, source from DPLL0, uncheck "Divide Selection:" and enter '3' in Generic Clcok Generator Enable:  (output to CAN should be at 40Mhz)
Click **GENERATE PROJECT** 


atmel_start_pins.h:
```
#define CAN_STDBY GPIO(GPIO_PORTC, 13)
```

driver_init.c:
```
	gpio_set_pin_level(CAN_STDBY, false);

	// Set pin direction to output
	gpio_set_pin_direction(CAN_STDBY, GPIO_DIRECTION_OUT);
	gpio_set_pin_function(CAN_STDBY, GPIO_PIN_FUNCTION_OFF);
```



### Adding Target IO component   
* Click **ADD SOFTWARE COMPONENTS**, expand **Middleware**, expand **Utilities**, select **STDIO Redirect** .. click **Add component(s)** (_TARGET_IO driver_ dependency automatically added)
* Click **_gear_** icon on _TARGET_IO_ component
* Under _COMPONENT SETTINGS_, change _Instance_ to `SERCOM2`
* Change COMPONENT SIGNALS RX: TX: to PB24 & PB25 respectively
* Change Baud rate: to 115200
* Click enable GCLK3 to source the _Slow_ clock to _Target IO_, and click **_gear_** icon, set  source GCLK3 to XOSC32K and set division: to 1. Click close - output frequency of GCLK3 should be 32.768 kHz
* Click _GENERATE PROJECT_
* Click OK on Project Summary dialog
