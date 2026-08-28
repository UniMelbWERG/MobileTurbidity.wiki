
28/8/26
Dry read - remembers turbidity values from previous wet read. Doesn't trigger pump.

Can change turbidity values to integer if helpful.

Intermittent fault - ADC values passing to string incorrectly (e.g. turbidity reading > 5000 mV). Actual ADC voltages were correct Sometimes, restarting fixed the issue. Uploading blink.ino and then re-uploading code fixed the issue at other times.


