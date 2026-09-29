This is based off the MELT logger with some modifications:
* It has an onboard motor driver https://www.pololu.com/product/713 to facilitate pump control in both directions, this also provides a speed control option which we are setting at 100% for V1
* Rather than use the solar regulator onboard the Sparkfun Pro RF, we are using the Maker MPPT 1a lithium solar charge controller (https://www.makerstore.com.au/product/mb-elc-pv-mppt-1s/) connected directly to the VIN pin, this stops the unit from restarting.
The 5v step-up regulator supplying the ADC has been swapped for the Pololu step-up/step-down regulator https://www.pololu.com/product/4084 to eliminate solar power interference.


<img width="1642" alt="Turbidibuoy_V1" src="https://github.com/user-attachments/assets/e3fe015a-17fb-4229-ba82-a344d00745b3" />
