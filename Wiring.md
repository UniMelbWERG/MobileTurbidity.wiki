cut 1- 40cm length of 10core ribbon cable which will be used to connect the PCB to the level, turbidity, temperature and leak sensors. 

The table below shows MULTICORE ID, PCB TERMINAL LABEL(see image) and WHAT IT DOES:

      -                    GND                               spare GND

      10c1 (red stripe)    ALS +                             level sensor +12V

      10c2                 ALS SIG                           level sensor signal

      10c3                 GND                               temperature GND

      10c4                 TEMP +                            temperature sensors positive

      10c5                 TEMP DATA                         one-wire temperature data line

      spare                GND                               spare ground

      p1                   PUMP                              pump motor

      p2                   PUMP                              pump motor

      10c6                 GND                               ground used for als sensor and 1-wire temperature sensors

      10c7                 TURB +                            power to the turbidity sensor

      10c8                 TURB SIG                          signal wire from the surbidity sensor

      1                    GND                               solar input ground

      2                    SOLAR +                           solar input positive (pre-regulated only)

The leak detector is connected to cores 10c9 and 10c10.


<img height="400" alt="20261008_094206" src="https://github.com/user-attachments/assets/b51f8f3c-6bb7-4fba-b136-cb2e08b63e9d" />

<img height="400" alt="Turbidibuoy_V1rotated" src="https://github.com/user-attachments/assets/441fce8f-3506-4d07-afab-05888e9bf29a" />

<img width="1495" height="1060" alt="WiringTurbidibuoyV1" src="https://github.com/user-attachments/assets/6462b87e-1891-4a56-8bd2-c9352fb55f6d" />

