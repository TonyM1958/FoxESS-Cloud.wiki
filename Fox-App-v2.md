Information based on frequent questions about how the new Fox App works. For a quick tour of the app, go to Me, Links and select the Tutorials tab.

This section refers to old and new inverter models. Whilst these can vary with firmware updates, newer inverters are second generation designs (KH, H1-G2, H3 Pro, H3 Smart, EVO etc) and older inverters are first generation (H1, H3, AIO)

It also refers to:
a) the Fox ESS Cloud website - this can be found [here](https://www.foxesscloud.com/v2/login). Use the same username and password as the Fox app. If you open the web site in Chrome, after logging in, tap the Chrome menu and then Add to Home Page. This will create an app shortcut so you can go directly to the Fox v2 web site page next time.
b) the Energy Stats app. This can be found in your app store. You will need to generate an API key for this - details are given when you first open the app.

<h2>Quick Settings</h2>

<img width="571" alt="image" src="https://github.com/user-attachments/assets/63ab3617-7512-4ca4-bfd7-f019f56d4cb5" />

This screen allows you to set some basic inverter operating parameters:
<br><br>
<b>System Max. SOC</b>: on older inverters, this sets the battery SoC where grid charging will stop. It has no effect when you are running Mode Scheduler (see below). On newer inverters with up to date firmware, this setting limits charging from solar (including when Mode Scheduler is enabled) - see [below](#setting-max-soc).

<b>System Min. SOC</b> (also known as Battery Reserve or Min SoC On Grid): sets the battery SoC where discharging will stop when the inverter is operating on-grid and is not running Mode Scheduler. If Mode Scheduler is enabled, you will get an error trying to change this value and you need to set Min SoC via Mode Scheduler as explained [here](#mode-scheduler-web-settings). 

<b>Off Grid Min. SOC</b> (also know as Min SoC): this sets the battery SoC where discharging will stop when the inverter is operating off-grid. When you reach this, EPS power from the inverter will stop. The off-grid Min SoC must be the same or less than Min SOC On Grid.

<b>Work Mode & Mode Scheduler</b>: allows you to configure the inverter work mode as explained [here](#work-mode).

<b>Battery Heating</b>: allows you to configure the battery heating, if your battery supports it. If you have heating and this option isn't present, you may need to your inverter and battery firmware updated.

<b>StormSafe Charging</b>: enable or disable charging from the grid when there are weather warnings for your area.

<b>Export Limit</b>: sets the maximum power (in Watts) that is allowed to be exported to the grid. This must not be set higher than the maximum export allowed by your network operator (DNO). Inverters also have an export current limit. These values should be set by your installer.

<b>Import Limit</b>: sets the maximum power (in Watts) that is allowed to be imported from the grid if your inverter supports this. Import limits are explained [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Import-Limit). This value (if present) should be set by your installer.

<h2>Grid Charge Times</h2>

There is no longer a link to set the grid charge times in the Fox ESS app or web site. You should configure a Force Charge time period in Mode Scheduler instead. When you enable Mode Scheduler, any grid charge times you previously set will be removed.

If you still want to use or edit the grid charge times, you need to first disable Mode Scheduler and then use the inverter front panel (Settings, 0000, Battery, Charge Time) or the Energy Stats app (Settings, Battery, Charge Schedule):
<br><br>
<img width="584" alt="charge times" src="https://github.com/user-attachments/assets/f3de49e0-768f-4d12-81df-13b7e8f7e9bb" />


<h2>Work Mode</h2>

<img width="600" alt="image" src="https://github.com/user-attachments/assets/930a2a39-1fb4-44f1-9e3e-a5c42ca4c91d" />

Tap the Work Mode on the Home page to access the work mode settings and then tap the double arrows to make changes.

The basic work modes are explained [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Inverter-Work-Modes)

If your work mode shows "VPP Controlled", then your inverter is being controlled by a cloud service (such as Amber) and you cannot make local changes to your settings. You need to contact your cloud service provider and ask them to off-board your inverter to regain control over the settings.

<h2>Mode Scheduler</h2>

If you don't see Mode Scheduler in the Advanced section, you may need to get your inverter firmware updated.


If you set the work mode to use Mode Scheduler and click the blue arrows, you can set and edit different time periods. You see a screen similar to this:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/c4313744-5d51-4dc7-9223-b7056c30f1dd" />
<br><br>
System Min. SOC and System Max. SOC are shown on the Mode Scheduler screen. Don't be fooled, these settings are nothing to do with Mode Scheduler. They only affect inverter operation when Mode Scheduler is NOT enabled. When setting time periods in Mode Scheduler, each time period you create is set with Min SoC 10% and Max SoC 100% and these over-ride your system settings. You cannot change these values within the Fox app and you will need to use the web site (Quick Settings, see below) or Energy Stats app (Settings, Inverter) if you want to make changes.
<br><br>
To add a time period, click Add a Schedule:
<br><br>
<img width="600" alt="image" src="https://github.com/user-attachments/assets/822fe84a-3007-43bb-be49-3877c7be6f1d" />
<br><br>
You can now set a time and a work mode (one of the basic modes, Force Charge or Force Discharge). <i>The end time must be after the start time and a time period cannot pass through midnight. If you see the message "Please select a time period with no mode assigned", your times overlap another time period and you must change the time before you can save it, or go back and remove the clashing time period. Do not set a user time period that starts at 00:01 as this may not work because the Remaining Time period pre-empts this by starting at 00:00. If you use 00:00 instead, this seems to work</i>
<br><br>
Each time period you set can be enabled or disabled. 
<br><br>
For force charge, you can also configure:
<br><br>
<b>Charging Cut-Off SOC</b>: sets the battery SoC where charging from the grid should stop. This should work on newer inverters but is not supported on older inverters. For older inverters, you need to use the web site or Energy Stats app to configure Max SoC within a time period to limit charging. In any case, once the grid charge SoC is reached, the battery will continue to charge to 100% from solar.<br>
<b>Charge Power from Grid</b>: sets the AC power to use for charging on newer inverters. On older inverters, the charge power is fixed (up to 5kW or the inverter rating) and you cannot alter the charge rate within a time period.<br>
<b>Charging from Grid Enabled</b>: if this is on, the charge power is used. If this switch is off, the charge power is 0W and the battery will not charge or discharge and your house will run from the grid. On older inverters, where charge power is not supported, the battery will charge even if charging is disabled.

For Force discharge, you can also configure:

<b>Discharge Cut-off SOC</b>: sets the battery SoC where discharging should stop. On newer inverters, battery discharge will stop when the SoC falls to this level and the house load will be met from the grid for the remainder of the time. On older inverters, the system will revert to self use mode and the battery will supply the house load until Min SoC.<br>
<b>Forced Discharge Power</b>: sets the AC power output by the inverter to supply the house load and export. If the house load exceeds this value, any excess will be drawn from the grid. If the house load is lower than this, any excess will be exported (up to the export limit). If this value is 0W, the battery will not discharge and the house load will be drawn from the grid.

<i>Force Discharge on newer inverters configured using the Fox app or web site currently draws power from the grid instead of the battery after Discharge Cut off SoC. If you use Energy Stats (v2.209 or later) to configure your schedules using the Advanced options, try settings Import Limit = 0. You can also set an Export Limit for the Force Discharge time period.</i>

<h2>Mode Scheduler Web Settings</h2>

If you access your Dashboard via the Fox ESS v2 web site and then find Work Mode, Details, you can check your Mode Scheduler settings.
<br><br>
<img width="299" height="98" alt="image" src="https://github.com/user-attachments/assets/b4bbd2f0-c55f-4354-bcdb-42a815194889" />
<br><br>
The Work Mode page looks like this:
<br><br>
<img width="640" alt="Scheduler" src="https://github.com/user-attachments/assets/7198ca5f-e87e-469d-9cc9-b3db39c33e21" />
<br><br>
To disable Mode Scheduler, you need to click the drop down and set a basic work mode.
<br><br>
Each time period, viewed via the web site, has specific Min and Max SOC settings. These are different to the system settings and these are the settings that will apply when Mode Scheduler is active. <b>You cannot see these settings in the app.</b>
<br><br>
<b>To change your Min SoC, you need to select Edit Schedule and edit all of the Mode Scheduler time periods. Changing System Min SoC in the app will make no difference.</b>
<br><br>
The Fox app also creates a default work mode period (Remaining Time Mode in the app, Remaining Time Slots on the web site). This is a hidden time period in the app that spans 00:00 to 23:59 with the work mode you select. You can see this using the web site but cannot delete it.
<br><br>
<img width="640" alt="default" src="https://github.com/user-attachments/assets/9ec72eea-6cea-443b-a9b9-6dad0bd81163" />

You can also edit your Schedules using the Energy Stats app (Settings, Inverter, Manage Schedules):
<br><br>
<img width="600" alt="Schedules" src="https://github.com/user-attachments/assets/2c9112de-0bf8-4e3f-acd9-ade926c70ef1" />
<br><br>
To edit your schedules in Energy Stats, tap the Schedule to enter edit mode and then select the time period you want to change. Select Advanced if you want to edit the Min Soc, Charge / Discharge power, Cut off Soc or pv / export / import limits. When you have made your chahges, tap Apply and then Save.

<h2>Still doesn't work</h2>

If you've set a schedule but the inverter appears to ignore it and just run in self use, it may be stuck running the Remaining Time Slot 00:00-23:59 and you may need to delete this time period. You can't do this using the Fox ESS app or web site but you can using the Energy Stats app, if needed:

+ Go to Settings, Inverter, Manage Schedules
+ Tap > to edit your schedule
+ Tap the period with time 00:00:00 - 23:59:59
+ Delete Time Period
+ Save

If you edit your schedules using the Fox app after doing this, it will put the Default Time Slot back again.

If you've done this and checked all your charge settings and your battery still won't charge, check your [Import Limit](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Import-Limit) is set correctly. You may need to ask your installer to change this setting.

<h2>Setting Max SoC</h2>

On newer inveters, there are now 2 Max SoC settings available via the installer settings:.
<br><br>
<img width="480" alt="settings" src="https://github.com/user-attachments/assets/684cbe0a-8f67-4b6f-b272-c2ccbdc1b624" />
<br><br>
<b>Max SoC From Grid:</b> the maximum SoC when using the grid charge settings (not when using Mode Scheduler)
<br>
<b>Max SoC:</b> the maxiumum SoC for the battery when charging from solar
<br><br>
These settings interact and you cannot set Max SoC lower than Max SoC From Grid. The app now sets Max SoC from System Max SoC. However, you cannot set this lower than Max SoC From Grid or you will get write failure.

If you want to change the settings, you need to ask your installer or Fox to update the installer settings. Or, from the inverter, try Settings, 0000, Battery, MaxSocFromGrid and reduce the value.
<br><br>
This affects grid charge times but not Mode Scheduler. If you want to charge the battery from the grid to a set level, you need to configure the Charging Cut Off SoC in your Force Charge Mode Scheduler time periods.

<h2>Analysis</h2>
The app now shows your generation, grid import and export like this:
<br><br>
<img width="579" alt="image" src="https://github.com/user-attachments/assets/4b061818-7492-4cc7-bfd9-754fefc0a55c" />
<br><br>
<b>Self-Consumption:</b> is based on your generation and grid export. To Load & Battery is just the difference and Self-Consumption is this value / your generation. If you exported more than you generated (by force discharging), your self-consumption will 0%. <i>If your system is AC coupled, PV generation may be 0 and these numbers are meaningless</i>

<b>Self-Sufficiency:</b> is based on your consumption (including system losses) and your grid import. From PV & Battery is just the difference and Self-Sufficiency is this value / your consumption. If you imported more than you consumed (by force charging), your self sufficiency will be 0%.

To many people, these figures will be meaningless as they only show 'absolute' self sufficiency. They do not take account of when you charge your battery from the grid and then export more than you imported (know as 'net' self sufficiency). The useful numbers on the screen are the amount your generated and consumed and how much you imported and exported from the grid.

The chart below this shows the power flow when 'Day' is selected: 
<br><br>
<img width="583" alt="image" src="https://github.com/user-attachments/assets/9c882c1f-f5e2-411b-b7af-f94d9e674123" />
<br><br>
Select 'Week', 'Month', 'Year' or 'Total' to show the long term statistics. Total shows the values by year since your inverter was installed:
<br><br>
<img width="572" alt="image" src="https://github.com/user-attachments/assets/bd974aef-dcc3-404a-a46e-718cb76f9c9a" />


<h2>Battery Info</h2>

<img width="568" alt="image" src="https://github.com/user-attachments/assets/b1e6bff7-51f8-4c92-bb91-bb3bbfe1b74f" /><br><br>
The battery information screen now shows the Battery SoC, status (Charging, Discharging, Idle), Current Power, Current Voltage, Remaining Energy and Temperature.

This shows the lowest cell temperature (as opposed to Battery Temperature, which is the BMS electronics temperature, up to 10C higher than the cell temperature). Within a stack of batteries, the lowest cell temperature is usually the bottom battery and temperatures rise by a few degrees as you go up the stack with the highest temperature in the BMS at the top.

The lowest cell temperature affects battery operation as explained [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Battery-Management#battery-temperature). If your battery cells are cold, they may not charge or discharge as fast as expected because the current is limited.

If you tap 'Info' and then 'Detailed Parameters', you see a screen similar to this with more information about your battery:
<br><br>
<img width="565" alt="image" src="https://github.com/user-attachments/assets/fbdbdd07-1acc-4474-8b69-0917ef419957" />
<br><br>
<b>Nominal Energy:</b> shows the rated capacity of your battery as supplied from the factory.

<b>SoC:</b> is the current battery state of charge.

<b>Remaining Energy:</b> is the energy stored in the battery. This is calculated from the Current Capacity (Nominal Energy x SoH) x SoC.

<b>Battery Power, Current and Voltage:</b> the current values from the battery.

<b>Min. Battery Temperature:</b> the lowest cell temperature, explained above.

<b> Daily / Total Discharged / Charged Energy:</b> the daily and total energy charged and discharged by the battery. The Energy Throughput (referred to in the battery warranty) is Total Discharged Energy + Total Charged Energy.

<b>SoH:</b> battery State of Health indicates the available / current battery capacity compared to the rated capacity (Nominal Energy). The current battery capacity is Nominal Energy x SoH.

<b>Battery Cycles:</b> the number of full / empty cycles the battery has completed. This is another way of measuring battery energy throughput over time.


<h2>History</h2>
11th May 2026 - updated for app v2.2.11.<br>
18th April 2026 - updated for Fox ESS cloud v2 web site changes to Quick Seettings and Mode Scheduler.<br>
25th March 2026 - updated for app v2.2.5 with changes to System Max SoC settings.<br>
7th March 2026 - updated for app v2.2.3, with changes to Import and Export Limit settings.
