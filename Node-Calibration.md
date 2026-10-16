# SED node initial calibration - 28 August 2026
* Completely encapsulated to prevent light ingress
* Lab temperature ~ 25 degC
* 7 standards: RO water (0 NTU), YSI polymer standards (943 NTU, 121 NTU), diluted YSI standards (15.125 NTU, 30.25 NTU, 60.5 NTU, 467 NTU).
* all glassware triple-rinsed. turbidibuoy single rinsed. 
* at least triplicate measures for each standard, more if needed to allow values to stabilise.

For the following plot, temperature compensation of -10.1 mV/degC has been applied as per initial estimates

<img width="346" height="240" alt="image" src="https://github.com/user-attachments/assets/efdea373-69fc-49c4-8ad3-08a1620e408b" />

Insights: calibration is linear. 

# SED, IN and OUT nodes calibration - 31 August 2026
* Completely encapsulated to prevent light ingress
* Lab temperature  ~15 deg C
* 5 standards: RO water (0 NTU), YSI polymer standards (943 NTU, 121 NTU), diluted YSI standards (60.5 NTU, 467 NTU).
* all glassware triple-rinsed. turbidibuoy double rinsed. 
* at least triplicate measures for each standard, more if needed to allow values to stabilise.

Note: there was no substantial difference between second turbidibuoy rinse and the actual measurement, therefore only single rinsing is required.

For the following plots, temperature compensation of -10.1 mV/degC has been applied as per initial estimates

<img width="346" height="240" alt="image" src="https://github.com/user-attachments/assets/d59b6a3f-a132-4dda-b731-45402ae3cfee" />

<img width="347" height="242" alt="image" src="https://github.com/user-attachments/assets/d9b8a059-ac60-47d4-887f-236bc3f85933" />

<img width="347" height="256" alt="image" src="https://github.com/user-attachments/assets/299a090a-63f0-4aa1-9926-ffbd6918b981" />

Insights: calibration is linear. Calibration slope is similar between all three units.

# Further IN node calibration - Sept/ Oct 2026
* Sensor output (mV) is strongly affected by temp (see Temperature calibration) - about 5-6mV per degC
* Using these relationships we can get temperature corrected relationship for turbidity at reference temp of say, 15degC. See below
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/97987461-8ab6-4ce8-ab0e-e646af8bb9e8" />

* After correcting for temperature, there is still substantial residual variation in mV.
* Residual standard errors are approximately 9.1, 11.3 and 24.8 mV at 0, 121 and 934 NTU, respectively.
* Using the current calibration (~2.62 NTU/mV), approximate 95% residual ranges (±1.96 SE) are:
* - 0 NTU: ±47 NTU; 
* - 121 NTU: ±58 NTU; 
* - 934 NTU: ±127 NTU.
* Absolute error increases with turbidity, but relative error decreases: about ±48% at 121 NTU versus ±14% at 934 NTU.
* These are not formal confidence intervals or final sensor accuracy estimates; they describe the current unexplained scatter around the temperature relationships.
* Further testing of the standards across temperature is needed to establish the sensor's actual prediction uncertainty. Might also be worth adding another standard. Could be around 500 NTU to fill in the large gap, or around 50-70 NTU which is likely to be closer to our expected measurements

# Standard calibration procedure - three point calibration
* Prepare standards: 0 NTU (RO Water), 121 NTU (YSI standard), 934 NTU (YSI standard) 
* Set turbidibuoy to read every 1 minute, switch on (ensure level sensor is in > 20 mm of water), and encapsulate. Put a small tube from the outlet hole at the top to prevent water going everywhere.
* Hang turbidibuoy from a large retort stand or similar
* Connect small tube to outflow at top of turbidibuoy and direct to waste vessel (later can be directed back into sample dish). Make sure outlet does not suck up discarded sample
* Start with less concentrated sample and work up 
* Pour a small amount of standard into a clean shallow dish (rinse first) then allow the turbidibuoy to draw a sample to single-rinse tubing and sensor. Discard standard
* Pour another small amount of standard into the dish then allow the turbidibuoy to draw a sample three times. Allow return water to go back into the glass dish to save standard.
* Record times of each sample and NTU of standard. Ideally, watch data string in terminal using a LoRA antenna, so that data can be verified live.
* Repeat with other standards
* Rinse well with tap water

To do: data processing and input