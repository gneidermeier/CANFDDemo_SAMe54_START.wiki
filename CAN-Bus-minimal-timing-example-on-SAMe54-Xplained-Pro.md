This guide will demonstrate a minimal software project to use the CAN module on SAMe54 Xplained Pro.

### Generating and importing starter project into Atmel Studio
* Open [Atmel START web based graphical configuration tool ](https://start.atmel.com/) and click **BROWSE EXAMPLES**
* Filter by _Category:_ (e.g. **I/O**) and/or _Board:_ (e.g. **SAM E54 Xplained Pro**)
* Select _LED flasher_ and click **Download Selected Example**
* In Atmel Studio, [File | Import | Atmel Start Project] and select the downloaded project bundle _LED flasher.atzip_
* Build (F7) and Debug (F5)

This demonstration will illustrate a minimal configuration of the CAN bus timing registers to achieve a CAN bus rate of 500 kHz. The SAMe54 CAN module must be clocked by a generic clock (_GCLK_). The LED Flasher example project as imported, has CPU clocked from the external oscillator (_XOSC1_) at 12 MHz. The GCLK instance can also be configured to use _XOSC1_ as well. 


### Add software component CAN driver 
* In _Atmel START_, switch to _DASHBOARD_ tab, click **Add software component**
* In **ADD SOFTWARE COMPONENTS** dialog, expand **Drivers**, select **CAN** and click **Add component(s)**
* Click the **_gear_** icon on _CAN_0_ component 
* Under _CLOCKS_ set _CAN_ to **_Generic clock generator 2_**
* Under _COMPONENT SIGNALS_ set _RX_ and _TX_ to pins **PB13** & **PB12** respectively
* Driver _Instance_ should indicate **CAN1**

On the DASHBOARD tab, scroll down to find the configuration for CAN_0 peripheral - look for the section _BASIC CONFIGURATION_
* uncheck FD Enable and BR Enabled if they are checked
* ignore Data Quality of Service for now (TODO: confirm what regs are affected by this setting)

In the CAN_0 configuration, look for the section _NORMAL BIT TIMING AND PRESCALER_
* enter **1** for _Baud Rate Prescaler_
* enter **17** for _time segment before sample point_
* enter **6** _time segment after sample point_
* enter **1** for _Data (Re)Synchronization Jump Width_ 
* Click **GENERATE PROJECT** (WARNING files modified will be overwritten)

Nearly finished .. additional code to configure CAN_STDBY (TODO: explain what this is, why needed and why have to add manually)

Add the following GPIO pin definition to atmel_start_pins.h:
`
#define CAN_STDBY GPIO(GPIO_PORTC, 13)
`
Add the GPIO pin setup into system_init() in driver_init.c:
`
void system_init(void)
{
	init_mcu();

	gpio_set_pin_level(CAN_STDBY, false);

	// Set pin direction to output
	gpio_set_pin_direction(CAN_STDBY, GPIO_DIRECTION_OUT);
	gpio_set_pin_function(CAN_STDBY, GPIO_PIN_FUNCTION_OFF);
`
Finally, add a periodic message generation to main():
`
void main()
{
	CAN_0_example();
}
`

With this working should be possible to see the CAN messages logged on the external tool.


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


### CAN peripheral timing register details

If the CAN bus is to be clocked directly by CPU clock (no baudrate prescale), then take 1/fCPU as the CAN bus time-quanta tQ, and dividing this into the CAN bit-time tBIT results in the following simplified expression ... 
* 12Mhz / 500k = 24
... resulting in one CAN bit-time tBIT corresponding to 24 CPU clock cycles tCPU.

* 24 fits the range of programmability accommodated by the CAN registers
* 1 tBIT @ 500k spans 24 CPU clocks, i.e.  tQ == tCPU  (no additional BRP required)
* Using sample-point at 75% ... 
*             NTSEG2 = 6
*             NTSEG1 = 24 - 6 - 1 = 17 
NTSEG1 is the sum of time-segment before sample point, plus time of the Prop segment. The Prop segment is not set directly, but rather, the value of NTSEG1 is sum of Prop Segment plus PhaseSeg1. Sync Segment is fixed at 1 tQ, and tSYNC does count toward total tBIT (24 tQ) and counts toward the 75% sample time. Therefore, 1 is subtracted from the NTSEG1 value.

*  | 1 | 17   | 6  |    ... showing  SynSeg 1, and PropSeg+PhaseSeg1 == 17 and PhaseSeg2 == 6
* values in _hpl_can_config.h_ are as calculated (input to registers decrement 1 ('one more than the programmed value is used')

SJW becomes important for properly calibrating the system accounting for component tolerance and bus length, but not critical for this lab experiment. 1 is used for re-syn jump width with no further justification.
