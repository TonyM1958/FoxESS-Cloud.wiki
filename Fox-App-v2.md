Information based on frequent questions about how the new Fox App works. For a quick tour of the app, go to Me, Links and select the Tutorials tab.

This section refers to old and new inverter models. Whilst these can vary with firmware updates, newer inverters are second generation designs (KH< H1-G2, H3 Pro, H3 Smart etc) and older inverters are first generation (H1, H3)

<h2>Quick Settings</h2>

<img width="555" height="280" alt="image" src="https://github.com/user-attachments/assets/1bcc2836-423d-494e-b596-3baee33aefa5" />

This screen allows you to set some basic inverter operating parameters:

<b>System Min. SOC</b> (also known as Battery Reserve or Min SoC On Grid): sets the battery SoC where discharging will stop when the inverter is operating on-grid and is not running Mode Scheduler. If Mode Scheduler is enabled, you will get an error trying to change this value and will need to disable Mode Scheduler first by setting one of the basic operating modes.

<b>System Max. SOC</b>: sets the battery SoC where grid charging will stop. This does not limit charging from solar. Changing this will no effect when you are running Mode Scheduler. This only affects Grid Charging settings, which are not accessible via the app. You will need to manage the grid charging in the Fox ESS web site or using 3rd party apps, such as Energy Stats.

<b>Backup Cut-off SOC</b> (also know as Min SoC): this set the battery SoC where discharging will stop when the inverter is operating off-grid. WHen you reach this, EPS power from the inverter will stop.

<b>Import Limit</b>: sets the maximum power that the inverter is allowed to be imported from the grid. Import limits are explained [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Import-Limit)

<b>Export Limit</b>: sets the maximum power (in Watts) that is allowed to be exported to the grid. This can be used to throttle exporting by the inverter but must not be set higher than the maximum export allowed by your network operator. Inverters also have an export current limit that should be set by your installer and that will take priority over the power limit.

<b>StormSafe Charging</b>: enable or disable charging from the grid when there are weather warnings for your area.


<h2>Work Mode</h2>

<img width="558" height="429" alt="image" src="https://github.com/user-attachments/assets/930a2a39-1fb4-44f1-9e3e-a5c42ca4c91d" />

Tap the Work Mode on the Home page to access the work mode settings and then tap the double arrows to make changes.

The basic work modes are explained [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Inverter-Work-Modes)

<h2>Mode Scheduler</h2>

If you set the work mode to use Mode Scheduler, you can set and edit different time periods. You see a screen similar to this:

<img width="577" height="608" alt="image" src="https://github.com/user-attachments/assets/c4313744-5d51-4dc7-9223-b7056c30f1dd" />

System Min. SOC and System Max. SOC are shown on the Mode Scheduler. Don't be fooled - these settings are nothing to with Mode Scheduler and are completely ignored. They only affect inverter operation when Mode Scheduler is NOT enabled. Instead, when setting time periods in Mode Scheduler, each time period is hard coded to set Min SoC to 10% and Max SoC to 100%. You cannot change these values within the Fox app.

To add a time period, click Add a Schedule:

<img width="563" height="376" alt="image" src="https://github.com/user-attachments/assets/822fe84a-3007-43bb-be49-3877c7be6f1d" />

You can now select a work mode - either one of the basic modes, Force Charge or Force Discharge. You can also set a time period when this mode will be active.

For force charge, you can also configure:

<b>Charging Cut-Off SOC</b>: sets the battery SOC where charging from the grid should stop. This should work on later inverters but is not supported on older inverters. For older inverters, you need to use the web site or Energy Stats app to configure Max SoC to limit charging. In any case, when the max grid charge SoC is reached, the battery will continue to charge to 100% from solar.<br>
<b>Charge Power from Grid</b>: sets the AC power to use for charging on later inverters. On older inverters, the charge power is fixed up to 5kW or the inverter rating and you cannot alter the charge rate.<br>
<b>Charging from Grid Enabled</b>: if this switch is on, the charge power is used. If this switch is off, the charge power is set to 0W and the battery will not charge or discharge and your house will run from the grid. On older inverters, where charge power is not supported, the battery will charge even if charging is disabled.

For Force discharge, you can also configure:

<b>Discharge Cut-off SOC</b>: sets the battery SoC where discharging should stop. On newer inverters, battery discharge will stop when the SoC falls to this level and the house load will be met from the grid for the remainder of the time. On older inverter, the system will revert to self use mode and the battery will supply the house load until Min SoC.<br>
<b>Forced Discharge Power</b>: sets the AC power by output by the inverter to supply the house load and export. If the house load exceeds this value, an excess will be drawn from the grid. If the house load is lower than this, an excess will be exported, up to the export limit. If this value is 0W, the battery will not discharge and the house load will be drawn from the grid.

<h2>Battery Info</h2>

<img src="https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/00ecace3-1a2e-4250-af7e-01b70dc02944.jpg" width=400>
<br><br>
The new battery information screen now shows the lowest cell temperature, as opposed to the previous Battery Temperature (which is the BMS electronics temperature, up to 10C higher than the cell temperature). This now gives a much better measure of the actual cell operating temperatures. The effect of temperature on battery performance is explained <a href="https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/Battery-Management#battery-temperature">here</a>.
<br><br>
Within a stack of batteries, the lowest cell temperature is usually the bottom battery and temperatures rise by a few degrees as you go up the stack.
<br><br>
If your battery cells are cold, they may not charge or discharge as fast as expected because the current is limited. You can check what the current limits are in the Fox app v2 by tapping your inverter on the home page and then selecting Detailed Parameters, Battery Information. You will see a screen like this:
<br><br>
<img width="560" height="759" alt="image" src="https://github.com/user-attachments/assets/5541bdbb-233e-4a14-8cc2-dbcf290753a7" />
<br><br>
The Battery temperature shown is the current lowest cell temperature. The Max charging and Max discharging current are the limits the BMS has set. To work out the effective battery charge power, multiple the Max charge current by the Battery voltage. Note that the BMS also limits the charging current when the battery SoC is above 97%, so you may also reduced charging due to this as well.
<br><br>
When setting charge times in winter, it's important to allow time for the battery to heat up and also charge at reduced power. This oftens means you need to double the time you would normally allow for charging.

<h2>Charge Times</h2>

<img src="https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/14e52986-16f4-4fbc-a8e3-da8fd965573a.jpg" width=400>
<br><br>
Fox has updated the way that Charge Times work in the App v2 so that you can enable / disable a time using the sliders shown above. Note that the sliders shown above do NOT enable / disable Charge from Grid; you need to enable / disable Charge from Grid by tapping on the time and changing the setting inside the time period.
<br><br>
When a time period is disabled, the time is cleared (00:00-00:00) and Charge from Grid is disabled, regardless of what is shown in the App. For a time period to be used, you must set the sliders shown above to Enable and then tap Submit.

<h2>Unsupported Function Code</h2>

When you try to change Min Soc On Grid (Battery Reserve), Min Soc or Work Mode, you may get the error "Unsupported Function Code". This happens when Mode Scheduler is Enabled and is because those settings are currently being controlled via the schedules and cannot be changed. To make changes, you must set Mode Scheduler to Disabled.

You may also get this error when setting Charge Times. It's the same reason, you cannot set Charge Times when Mode Scheduler is enabled as the schedules are controlling charging. In addition, when Mode Scheduler is enabled, any Charge Times that you have set will be removed from the inverter.

<h2>Times are incorrect</h2>

The times in the power and SoC charts in the App do not use the same time axes, so it may look like the times are wrong. If you tap the chart, a dotted line appears and the time is shown. Note that the dotted line that denotes the times is in different places on the top and bottom chart and do not line up correctly with the time shown.

<img src="https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/8b743447-1631-4e68-a494-209132b748c2.jpg" width=400>
<br><br>

<h2>Deleted time segments come back</h2>
Fox holds up to 8 time segments that can be enabled or disabled. When you save a schedule, previously used time segments are set to disabled but are not deleted.
<br><br>

This means, when you reload your schedule, you may see a mix of enabled and disabled time segments. The disabled time segments can be random and confusing. If you swipe left on a disabled time segment, it can be deleted to clean up what you see.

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
