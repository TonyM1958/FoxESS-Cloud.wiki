If your app shows this, your inverter is offline (the data logger is unable to connect to the Fox ESS cloud):
<br><br>
<img width="500" alt="offline" src="https://github.com/user-attachments/assets/5ea36126-6f9b-4807-a246-8aebd380c77b" />
<br><br>
## Check the data logger
The data logger (also called a dongle or WiFi dongle) has a red flashing light and a green flashing light. When it's working, the red light flashes once a second and the green light flashes around every 10 seconds.

If the red light is flashing fast, the data logger has lost it's connection to the internet.

## What to do
First, check your internet connection and router are working normally. Some people reset the router. Often, the connection is working but the data logger is unable to connect.

If your data logger is plugged in (not integrated or WL), then one option is to unplug the data logger from the inverter and then plug it back in again. This resets the data logger. The red light flashes fast for a few seconds and then (hopefully) settles down and flashes once per second. After 5 minutes, refresh the home page in the app and you should be back on line.

If this doesn't work, your data logger may have lost the WiFi password. With recent data loggers, you can reset the password via the app by going to Me, WLAN Configuration. You need to be next to the inverter as your phone will connect to the data logger over BlueTooth. <i>There is a rumour (not confirmed by Fox) that the Fox app v2.2.2 may corrupt the WiFi password but you may only notice this when the data logger needs to reconnect. Make sure you update to app v2.2.3 or later</i>

If your data logger is integrated and you have tried to reset the password and it's still not working, you may need to do a full system restart. There is a video guide [here](https://youtu.be/xBTtKaX-k14)