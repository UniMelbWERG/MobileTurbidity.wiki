This is based off the MELT logger with some modifications:
* It has an onboard motor driver https://www.pololu.com/product/713 to facilitate pump control in both directions, this also provides a speed control option which we are setting at 100% for V1
* Rather than use the solar regulator onboard the Sparkfun Pro RF, we are using the Maker MPPT 1a lithium solar charge controller (https://www.makerstore.com.au/product/mb-elc-pv-mppt-1s/) connected directly to the VIN pin, this stops the unit from unwanted restarting.
* The 5v step-up regulator supplying the ADC has been swapped for the Pololu step-up/step-down regulator https://www.pololu.com/product/4084 to eliminate solar power interference. 
* The usual MELT on/off switch has been replaced with a double-pole double-throw rocker switch from Jaycar https://www.jaycar.com.au/dpst-neon-illuminated-mini/p/SK0995 , this is mounted on the top side of the acrylic disk so the unit can be controlled without taking the PCB assembly out of the PVC housing.
* The peristaltic pump is smaller than previously used, this helps extend battery life and simplify motor switching controls.



<img height="400" alt="Turbidibuoy_V1" src="https://github.com/user-attachments/assets/2df90940-1c83-4459-b555-428ca7cf3d9c" />

<img height="400" alt="20261008_094040" src="https://github.com/user-attachments/assets/5a684a20-6212-4cf9-baec-7b81db69cdbc" />

The PCB is mounted on a 6mm thick acrylic base that fits neatly inside the turbidibuoy housing. The disc component is 97mm diameter and the rectangular component is 69mm x 152mm. The mounting screws are nylon M3 and the holes are threaded to suit.

<img width="300" alt="20260602_081357" src="https://github.com/user-attachments/assets/d503456a-1b24-473d-a2a6-e896321a18df" />
<img width="300" alt="20260602_081321" src="https://github.com/user-attachments/assets/a4a4de4b-1fbb-451d-a271-9b2d6fcc1e76" />




