# Brief:
With the introduced service function calls in v0.2.xx it is now possible to control the heatpump via this integration.
Since a lot of control is already possible in the Kodebach integration, I concentrated on controls not existing via ModbusTCP.

One good example is the anti-legionella function.
The iDM logic forces you to do at least every 7 days an anti-legionella treatment. Whilst this is safe and for sure a good option, there was still a huge gap between, no anti-legionella treatment at all or having it every 7 days.
This can be closed now with this integration.

Whilst I have to say, it is not recommended, you still have now the choice to do:
1. Anti-legionella treatment less often.
2. Make it dependent on water consuption, if you monitor the waterflow in Home Assistent as well.
3. Make it dependent on PV energy availability. to cover the extended electricity needs via PV power.

Whenever you want to have an anti-legionelly treatment, you
1. Activate the function via "set_hot_water_legionella_fct" and set it to "second_heat" instead of "off"
2. Set the desired target temperature via "set_hot_water_legionella_temp"
3. Set waiting days to 0 via "set_hot_water_legionella_days" by using value 0. This would ensure the next hot water generation will do the treatment
4. Activate the hot water generation or just wait, when you have a fixed hot water generation schedule.
   Trials showed this works only on standard hot water generation schedule. A hot water generation once triggered do not 
   activate anti-legionella function.
5. Deactivate the function via "set_hot_water_legionella_fct" by setting it to "off"

Make this 5 steps dependent via Home Assistent automations, to whatever you prefer to make it dependent on...
This integration now provides you with all needed service function to control the described steps...

**`Note:`**
Unfortunately you have to set the desired target temperature and the waiting days everytime you activate the anti-legionella function, because idm discards all values, when setting the function to off.
Alternatively you can simply use the **boost hot water** function. No real difference seen on actual hot water generation, but happy to receive more information via discussions ;-)

A few pictures how to setup the service in Home Assistant:

<img width="1217" height="454" alt="grafik" src="https://github.com/user-attachments/assets/b05cf235-3770-4c2d-9ad6-79cd0318c9d2" />


<img width="1228" height="349" alt="grafik" src="https://github.com/user-attachments/assets/f9956d51-8f6b-4dbd-ac0d-34dfd1f81272" />


<img width="1229" height="416" alt="grafik" src="https://github.com/user-attachments/assets/e1877afe-54f5-4070-9fa6-76ad1cc14c63" />
