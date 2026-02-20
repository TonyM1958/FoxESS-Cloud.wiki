Information based on frequent questions about how the new Fox App works. For a quick tour of the app, go to Me, Links and select the Tutorials tab.

This section refers to old and new inverter models. Whilst these can vary with firmware updates, newer inverters are second generation designs (KH, H1-G2, H3 Pro, H3 Smart, EVO etc) and older inverters are first generation (H1, H3, AIO)

It also refers a) the website - this can be found [here](https://www.foxesscloud.com/v2/login). Use the same username and password as the Fox app, and b) the Energy Stats app. This can be found in your app store. You will need to generate an API key for this - details are given when you first open the app.

<h2>Quick Settings</h2>

<img width="600" alt="image" src="https://github.com/user-attachments/assets/1bcc2836-423d-494e-b596-3baee33aefa5" />

This screen allows you to set some basic inverter operating parameters:

<b>System Min. SOC</b> (also known as Battery Reserve or Min SoC On Grid): sets the battery SoC where discharging will stop when the inverter is operating on-grid and is not running Mode Scheduler. If Mode Scheduler is enabled, you will get an error trying to change this value and will need to disable Mode Scheduler first by setting one of the basic operating modes.

<b>System Max. SOC</b>: sets the battery SoC where grid charging will stop. This does not limit charging from solar. Changing this will have no effect when you are running Mode Scheduler as it only affects Grid Charging settings, which are not accessible via the app. You will need to manage the grid charging in the Fox ESS web site or using 3rd party apps, such as Energy Stats.

<b>Backup Cut-off SOC</b> (also know as Min SoC): this sets the battery SoC where discharging will stop when the inverter is operating off-grid. When you reach this, EPS power from the inverter will stop. The off-grid Min SoC must be the same or less than the on-grid Min SOC.

<b>Import Limit</b>: sets the maximum power (in Watts) that is allowed to be imported from the grid if your inverter supports this. Import limits are explained [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Import-Limit)

<b>Export Limit</b>: sets the maximum power (in Watts) that is allowed to be exported to the grid. This can be used to throttle exporting by the inverter but must not be set higher than the maximum export allowed by your network operator (DNO). Inverters also have an export current limit that should be set by your installer and that will take priority over the power limit.

<b>Battery Heating</b>: allows you to configure the battery heating, if your battery supports it. If you have heating and this option isn't present, you may need to your inverter and battery firmware updated.

<b>StormSafe Charging</b>: enable or disable charging from the grid when there are weather warnings for your area.

<h2>Grid Charge Times</h2>

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6484f63c-b76c-47b1-89e7-c8d587c1b5ad" />

There is no longer a direct link to the grid charge times in the latest Fox app. Previously, these settings could be accessed by tapping the battery on the home page. If you want to edit the simple grid charge times, you need to use the website (Quick Settings) or Energy Stats app (Settings, Battery).

<h2>Work Mode</h2>

<img width="600" alt="image" src="https://github.com/user-attachments/assets/930a2a39-1fb4-44f1-9e3e-a5c42ca4c91d" />

Tap the Work Mode on the Home page to access the work mode settings and then tap the double arrows to make changes.

The basic work modes are explained [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Inverter-Work-Modes)

If your work mode shows "VPP Controlled", then your inverter is being controlled by a cloud service (such as Amber) and you cannot make local changes to your settings. You need to contact your cloud service provider and ask them to off-board your inverter to regain control over the settings.

<h2>Mode Scheduler</h2>

If you don't see Mode Scheduler in the Advanced section, you may need to get your inverter firmware updated.


If you set the work mode to use Mode Scheduler, you can set and edit different time periods. You see a screen similar to this:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/c4313744-5d51-4dc7-9223-b7056c30f1dd" />

System Min. SOC and System Max. SOC are shown on the Mode Scheduler screen. Don't be fooled, these settings are nothing to with Mode Scheduler and are completely ignored. They only affect inverter operation when Mode Scheduler is NOT enabled.

Instead, when setting time periods in Mode Scheduler, time periods are hard coded to set Min SoC to 10% and Max SoC to 100% and these over-ride your system settings.

You cannot change the values for a time period within the Fox app. You need to use the web site (Quick Settings) or Energy Stats app (Settings, Inverter) if you want to make changes.

To add a time period, click Add a Schedule:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/822fe84a-3007-43bb-be49-3877c7be6f1d" />

You can now select a work mode - either one of the basic modes, Force Charge or Force Discharge. You can also set a time period when this mode will be active.

Each time period you set can be enabled or disabled. 

For force charge, you can also configure:

<b>Charging Cut-Off SOC</b>: sets the battery SoC where charging from the grid should stop. This should work on newer inverters but is not supported on older inverters. For older inverters, you need to use the web site or Energy Stats app to configure Max SoC within a time period to limit charging. In any case, once the grid charge SoC is reached, the battery will continue to charge to 100% from solar.<br>
<b>Charge Power from Grid</b>: sets the AC power to use for charging on newer inverters. On older inverters, the charge power is fixed (up to 5kW or the inverter rating) and you cannot alter the charge rate within a time period.<br>
<b>Charging from Grid Enabled</b>: if this is on, the charge power is used. If this switch is off, the charge power is 0W and the battery will not charge or discharge and your house will run from the grid. On older inverters, where charge power is not supported, the battery will charge even if charging is disabled.

For Force discharge, you can also configure:

<b>Discharge Cut-off SOC</b>: sets the battery SoC where discharging should stop. On newer inverters, battery discharge will stop when the SoC falls to this level and the house load will be met from the grid for the remainder of the time. On older inverters, the system will revert to self use mode and the battery will supply the house load until Min SoC.<br>
<b>Forced Discharge Power</b>: sets the AC power output by the inverter to supply the house load and export. If the house load exceeds this value, any excess will be drawn from the grid. If the house load is lower than this, any excess will be exported (up to the export limit). If this value is 0W, the battery will not discharge and the house load will be drawn from the grid.

Mode Scheduler also now sets a default work mode, under Remaining Time Mode. It's important to understand how this works as it creates another, hidden time period that spans 00:00 to 23:59 with the work mode you select. This inherits a random Min SOC from the first time period in your schedules. If you edit your schedule using the web site or Energy Stats, you will need to delete this extra time period as they will not allow you to save time periods that overlap.

<h2>Battery Info</h2>

<img src="https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/00ecace3-1a2e-4250-af7e-01b70dc02944.jpg" width=600>
<br><br>
The new battery information screen now shows the lowest cell temperature, as opposed to the previous Battery Temperature (which is the BMS electronics temperature, up to 10C higher than the cell temperature). This now gives a much better measure of the actual cell operating temperatures. The effect of temperature on battery performance is explained <a href="https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Battery-Management#battery-temperature">here</a>.
<br><br>
Within a stack of batteries, the lowest cell temperature is usually the bottom battery and temperatures rise by a few degrees as you go up the stack.
<br><br>
If your battery cells are cold, they may not charge or discharge as fast as expected because the current is limited.

<h2>Agile Integration</h2>

Fox has added a tab for Agile Integration into the App under Mode Scheduler. This is configured with your Octopus account information so it can lookup pricing. The integration provides 2 modes of operating:
<br><br>

+ price: charging slots are setup when the price drops below a trigger price each day
+ time: a fixed number of 30 minute charging slots are setup using the lowest prices available each day

When you enable the Agile Integration, Fox takes over control of the your inverter from the cloud. The inverter is set into schedule mode and schedules are downloaded and updated by Fox. When you do this, you are locked out of making changes. This means you can no longer make:

+ changes in work mode
+ changes in Min Soc and Min Soc On Grid
+ setting charge times

When setting charge slots, the Agile integration may raise your Min Soc up to 100%. As a result, the battery isn't available when the charge slots end. To enable it again, you have to disable Mode Scheduler but it is automatically enabled again as long as you have the Agile integration configured...

Because of these issues, in my opinion, you should not configure Agile Integration for your inverter. If you have done this and want to disable it, you need to remove your Octopus account information from the app / web site.

There are alternatives to manually setting your charge times to match the Agile pricing. Some people use automations in Home Assistant. I use 'daily.ipynb' as described <a href="https://github.com/TonyM1958/FoxESS-Cloud/wiki/Using-Jupyter-Notebook">here</a>. You can also run this as a scheduled job using Saturn Cloud as described <a href="https://github.com/TonyM1958/FoxESS-Cloud/wiki/Using-Saturn-Cloud">here</a>
