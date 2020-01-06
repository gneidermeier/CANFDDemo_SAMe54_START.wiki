This guide will demonstrate a minimal software project to use the CAN module on SAMe54 Xplained Pro.

LED Flasher example project as imported, has CPU clocked from the external oscillator (XOSC1) at 12 MHz.

CAN module must be clocked by a GCLK source. The GCLK can in turn source its clock reference by the external oscillator - does not necessarily need to be sourced from DPLL (are there advantages?)

* Use CPU 12Mhz of default projct
* Add CAN module ... intend 500k
* CAN module at 500k so CAN bit-time tBIT = 1/500k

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

Open START, add CAN module, uncheck FD and BR enabled, enter 1, 19, 2, 1 under NORMAL BIT TIMING.
SJW becomes important for properly calibrating the system accounting for component tolerance and bus length, but not critical for this lab experiment. 1 is used for re-syn jump width with no further justification.

CAN_0 component at same freq. as CPU and can be clocked also from GCLK0 for now.
Under COMPONENT SIGNALS set RX and TX to pins PB13 & PB12 respectively
Driver Instance should indicate CAN1

GENERATE PROEJCT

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


# add serial port IO







