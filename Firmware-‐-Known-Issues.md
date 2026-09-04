
28/8/26

Can change turbidity values to integer if helpful.

Intermittent fault - ADC values passing to string incorrectly (e.g. turbidity reading > 5000 mV). Actual ADC voltages were correct Sometimes, restarting fixed the issue. Uploading blink.ino and then re-uploading code fixed the issue at other times.
IN is particularly problematic. Uploaded blink.ino and then re-uploaded code at 9:46, fixing the issue temporarily. Issue restarted at 10:14 while unit was running, after 28 measures. 
Also happened to OUT after re-uploading code, but then returned to normal after restart at 11:32.
Also happening to SED after re-uploading code

SED: dry start (ALS sensor out of water): failed on measure 2 repeatedly. wet start (ALS sensor in water): succeeded repeatedly. 

repeated start-up tests:
SED:
1. dry start: failed on measure 2
2. dry start: failed on measure 2
3. wet start: succeeded
4. dry start: failed on measure 2
5. dry start: failed on measure 2
6. wet start: succeeded
7. wet start: succeeded. Then taken out of water: continued to succeed. Then put back in water: continued to succeed. 

IN:
1. dry start: failed on measure 2
2. dry start: failed on measure 2. Then put in water: continued to fail
3. wet start: succeeded. Then taken out of water: continued to succeed. Then put back in water: continued to succeed. 
4. dry start: failed on measure 2
 
OUT: 
1. dry start: failed on measure 2
2. dry start: failed on measure 2. Then put in water: continued to fail
3. wet start: succeeded. Then taken out of water: continued to succeed. Then put back in water: continued to succeed. 
4. dry start: failed on measure 2

Very consistent behaviour. Effect of ALS sensor, only on initial read. Doesn't matter if the value is negative or positive, jsut that it's less than minh2o (20mm). 

Tried restoring old commits. error reproduced with code back to 2023. 

To do: see if issue is replicated on a MELT board. 

01/09/2026

the problem still occurs on measure 2 on melt boards with 3-12V and 3-5V regulators onboard but without motor driver breakout!
the problem does not occur at all on melt boards with only a 3-12V regulator!

using a melt board with the 2 regulators, measuring the voltages going into the ADC make sense (don't agree with the data produced through the I2C bus.

tried shortening the "datastring" by commenting out filesize and upload_time but no improvement...

next try measuring the voltages of the I2C bus to make sure it doesn't exceed 3.3V...  Result: I2C doesn't exceed 3.3V from GND

p/erhaps this is a problem that was on V105 and not V107??

might be good to go forward with a script based off Kai's ADC program but work in median rather that mean adc results, this could incorporate the sediment adc measures instead of doing them seperately...

2/09/2026
tried v107 on the turbidibuoy using 3 adc channels and it worked fine, could not fault it with channel 0 level.
Now to add the motor driver control to check for problems...  program changes up to the start of the loop are compiling and not causing level issues..continue to edit loop..

check that making adc2 measure into int rather than float is causing issues?

this code is used to clear the old adc values on version 107 (ADS1X15.h):

 sensor.adc[adcChannel].measure[0] = 0;   // Reset or clear any previous voltage reading for the first sample ([0]) of the selected ADC channel

3/09/2026
V107 with additional turbidibuoy code now compiles except for one line 

4/9/2026 KR
To do - investigate why ADC library (<DFRobot_ADS1115.h>) is different from MELT (ADS1X15.h) and if ADS1X15.h can be used.

OUT - quick connector for ALS ground wire is not clamping properly.