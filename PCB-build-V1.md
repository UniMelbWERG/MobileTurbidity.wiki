This is based off the MELT logger with some modifications:
* It has an onboard motor driver https://www.pololu.com/product/713 to facilitate pump control in both directions, this also provides a speed control option which we are setting at 100% for V1
* Rather than use the solar regulator onboard the Sparkfun Pro RF, we are using the Maker MPPT 1a lithium solar charge controller (https://www.makerstore.com.au/product/mb-elc-pv-mppt-1s/) connected directly to the VIN pin, this stops the unit from restarting.
The 5v step-up regulator supplying the ADC has been swapped for the Pololu step-up/step-down regulator https://www.pololu.com/product/4084 to eliminate solar power interference.


<img width="1000" alt="Turbidibuoy_V1" src="https://github.com/user-attachments/assets/e3fe015a-17fb-4229-ba82-a344d00745b3" />

The PCB is mounted on a 6mm thick acrylic base that fits neatly inside the turbidibuoy housing.

<img width="1000" alt="20260602_081357" src="https://github.com/u
<img width="1000" alt="20260602_081321" src="https://github.com/user-attachments/assets/a4a4de4b-1fbb-451d-a271-9b2d6fcc1e76" />
ser-attachments/assets/d503456a-1b24-473d-a2a6-e896321a18df" />


