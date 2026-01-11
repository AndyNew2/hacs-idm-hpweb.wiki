# Welcome to the hacs-idm-hpweb wiki!

Wanting such a detailed view of iDM internal parameters:

<img width="1193" height="928" alt="grafik" src="https://github.com/user-attachments/assets/8efa7169-d1c7-4ca9-84ca-97ac81f12910" />

With this integration you will have it...


A defrost procedure in more detail, here see:
<img width="1449" height="1025" alt="grafik" src="https://github.com/user-attachments/assets/42ad7810-8a64-470e-8f24-fd96ce1f590d" />





## Statistics ##

If you enabled statistics values (see installation page for details), you will have all statistics values from iDM heatpump in Home Assistant.
This gives you the possibility to calculate:
APF (JAZ) by using the current year values: e.g. APF(JAZ) for heating: sensor for cur. year / sensor for el. cons. cur. year
You can have a overall APF (JAZ) just by adding all heat and consumption values together: So just add: heating power from heating+cooling+hotwater to have the current year total power generated. Do the same for the el. consumption.

You will have the choice to substract defrost power (which is in my opinion correct) or leave it out. It is up to you.
That is why I not hardcoded the APF (JAZ) entities in the integration. It is easy to generate them yourself with the sensors provided. Everybody could calculate as you want. 
If you have the possibility to read out the power consumption on a more realistic sensor, you could use this sensor for having a real APF (JAZ), not just a iDM heatpump estimated one. You could even compare the real power consumption with the one from iDM.
Im my case there is a difference of over 20% higher real el. power consumption, due to:
- The iDM value do not consider standby power consumption nor any flow pump. The value just represents compressor with air ventillator
- There might be more power consumptions, as NavigatorPro modules..
