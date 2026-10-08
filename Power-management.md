Turbidibuoy is powered by a 6000mAh LiPo battery which is maintained by a 0.5watt 6volt solar panel and MPPT solar reglator.

<img  height="200" alt="mppt" src="https://github.com/user-attachments/assets/0ff758b8-cb7d-4f7c-9550-a56ab8eb14d4" /> MPPT solar regulator


For the first test of the OUT node we placed the system in an open black bin, partially filled with water, and left out in the sun on an hourly timestep for 2 1/2 days. While that was running, the SED and IN nodes were logging indoors (no solar) on a one minute timestep but with their pumps disconnected. 
Upon inspection post-test, we noticed a loose connection on the solar input which may explain the poor solar charging performance.

During the test, the OUT and IN loggers drew very similar power, keep in mind that OUT was on hourly timestep but hav the pump connected and the IN logger was on a one minute timestep but no pump connected.

<img width="800"  alt="Screenshot 2026-09-22 085712" src="https://github.com/user-attachments/assets/097cc450-23fe-406a-9b66-16e311f16130" />


Next step was to measure static/non-powered resistance of the supply terminals. After removing the battery, we measured the resistance across supply terminals which came to 700k ohms. This equates to 4.2V/700kohm = 10uA. This is negligable draw.

With the OUT systm indoors, we used the OTII 3 power monitoring system to analyse the power usage.
At first test of the V017 system, the deep sleep cycle was consuming 11mA or 46 mW at 4.2V.
We should be able to significantly reduce this as the MELT logger system is capable of 1.6mW!

<img width="800"  alt="image" src="https://github.com/user-attachments/assets/b206534b-b88c-4112-ba85-aecb879885d8" />


**28/09/26**

Since the above trace, the code was changed to bring the sleep current down from 11mA to 1mA. This was done by changing the status of SLEEP_ENABLED to 'true' and adding 'turnOff12V()' to the start of 'void sleep'. This code has been uploaded to the 3 turbidibuoys and they still behave well. Hopefully this will result in battery life of at least 1 month on an hourly timestep but this needs to be tested outdoors to confirm.


