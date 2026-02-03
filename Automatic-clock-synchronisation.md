iDM provides a full featured clock in the heatpump including daylight savings.
However even being connected to the internet, I have not seen a synchronisation to clocks in the internet (as used on Linux or Windows).
Therefore the clock slowly drifts away and all your clock controlled logic gets slowly out of sync.
I noticed a drift of 2 - 3 minutes over 2 years.
Usually this is no bigger issue, sometimes you wanted to have control, when e.g. hot-water generation is started. You could define a slot in the iDM GUI to limit it to a certain time period, and you may want to control at the same time a battery buffer to release power at this time. In such situations, it is important you could trust, the iDM heatpump is starting prompt, so you are not waisting energy..

This integration give you the possibility to do so, but just configuring an accepted time delay.
Initiate a re-configure for the iDM Heatpump Web integration and you need to enter following data for the following fields (currently the last two ones):

### max clock deviation (CLOCK_SET_DEVIATION)
When 0 the function is disabled. So set it to 3 or more seconds, you could accept as deviation. The higher the value, the less often a synchronisation is executed. A recommended value is 5 seconds, seems to be a good compromise between accuracy and synchronisations events.
Please note, since the clock value is read on seconds base from iDM heatpump a second inaccuracy cannot be prevented. Therefore the lowest configurable time difference is 3 seconds. However whenever a sync is executed, the time is set a precise as possible.

### start hour to execute clock synchronisation (CLOCK_SET_HOUR)
Define the hour of the day, when the clock check and if needed synchronisation is executed. By default I propose 2 = 02:00 in the night.
As most users define a EVU clock lock around this time, the heatpump is not running at that time and will prevent any sync issues. 
I have never personally seen a problem when setting the clock, while the heatpump is running, however this is just for safety. You can define the check time based on hour from 0 - 23.