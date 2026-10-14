Onboard the Turbidibuoy, we have the following sensors:
1. Water level sensor - ALS pressure transducer vented for atmospheric pressure compensation, 12V supply, 1-5V signal

2. Turbidity sensor - TST-10, Digikey
[AAS-920-617C-Thermometrics TST10-022724-web.pdf](https://github.com/user-attachments/files/33316098/AAS-920-617C-Thermometrics.TST10-022724-web.pdf)
The internal potentiometer is adjusted to 750 ohms (or as close as possible) to obtain sensitive span. A 470 ohm resistor needs to be installed in series with the GND line and a 4.7k ohm pull-down resistor needs to be installed on the signal line. 
<img height="400" alt="20261012_112159" src="https://github.com/user-attachments/assets/2aded5f3-52d2-4d2b-b45c-bfd69d5407a8" />


3. Leak detection sensor - This is made from two nickel-plated screws connected to channel 2 of the ADC as follows:

    screw one - connects to the signal voltage input and a 1.5 M ohm resistor, the other side of the resistor is connected to negative.

    screw two - connects to a 10k ohm resistor, the other side of the resistor is connected to 5V+. 

Both screws are attached to the open-water temperature probe (50mm from the tip of the temp sensor) using heatshrink, the probes are insulated from each other by a seperate heat shrink which comes as part of the open water temperature sensor. 

<img height="400" alt="ALS probe" src="https://github.com/user-attachments/assets/0c93a296-b2b7-4b66-a656-857448d2d0e0" />
<img height="400"  alt="20260914_153611" src="https://github.com/user-attachments/assets/d308589f-c945-4fb5-84f6-581e4d6bc1a7" />
<img height="400"  alt="20260520_110607" src="https://github.com/user-attachments/assets/d659aa17-de5b-4974-8001-c28f5539c6fe" />

The three temperature sensors are for temperature compensation and data interpretation.

4. Real-time clock temperature - Comes integrated on the RTC breakout board
5. Open water temperature - 1-wire waterproof temperature sensor DS18B20
6. Turbidity sensor temperature - 1-wire temperature sensor DS18B20, transistor-type body mounted inside the turbidity sensor.
<img height="400" alt="20261012_111339" src="https://github.com/user-attachments/assets/23d07ab5-b9ba-476d-912e-0f9f96808df8" />

<img height="400" alt="20261012_111303" src="https://github.com/user-attachments/assets/d0ee357d-b9d1-4ff7-a14c-4ab7977befa2" />


