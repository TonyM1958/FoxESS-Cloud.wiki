It's useful to understand how the parameters are used in charge_needed() when predicting charging / discharging.

The model used for estimating the charge needed and the allowances made for losses is described [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/How-does-it-work%3F)

Here are explanations of some of the configuration parameters that can be used to tailor the model:

## Contingency
Contingency allows you to vary how conservative the battery charging is. Contingency allows for a variation in your consumption compared to the predicted value and provides a level of extra charge to allow for variations.

The setting for charge_needed is 'contingency' and the default value is 15 (which means 15%).

## Special Contingency
There are days when consumption might vary more than normal, so charge_needed() has a facility for 'special_days' and 'special_contingency'. Special days are a list of MM-DD values that should use special contingency.

The default values for special days are ['12-25', 12-26', '01-01'] and special contingency is 25 (25%).

## Charge Current
The biggest determinant of the time it takes to add a given level of charge to your battery is the Max Charge Current set on the inverter. The setting for this in charge_needed() is 'charge_current'.

The default value for this is the max charge current from the data sheet for your inverter model: 26A for AIO, 35A for H1, 40A for H1-G2 and 50A for KH.

If you reduce the Max Charge Current setting on the inverter, use 'charge_current' to tell charge_needed() what you have set so it can work out the correct time to allow for charging.

## Battery Voltage / Battery Count
The overall battery voltage is the sum of voltage of each battery (connected in series). Charge_needed uses the settings 'bat_volt' as the nominal voltage of a battery. The default value is 53. This number is used to work out how many batteries there are, by dividing the overall battery voltage by the nominal voltage and rounding the result to a whole number.

## Battery Resistance
The batteries can be modelled as an ideal battery cell (with an open circuit voltage or OCV) and an internal resistance.

Here's how you can work out the internal resistance using the Battery Voltage (InvBatVolt) and Battery Current (InvBatCurrent). Find the time when the battery started charging from the grid:

<img src="https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/eb4e88bf-c190-41e5-ba1f-c6c3614bd2ff">

The battery current changes from 08.A to -16A, so the current change is 16.8A. The voltage changes from 313.3V to 321.2V due to the change in current, giving a voltage change of 7.9V. As no charge has been added to the battery, this change represents the change in terminal voltage due to the internal resistance. The battery internal resistance is dV/dI (change in voltage / change in resistance).

In this example, the internal resistance of all of the batteries is 7.9 / 16.8  = 0.47 ohms. There are 6 batteries in series, so the average resistance of each battery is 0.078 ohms.

The setting for charge_needed() is 'bat_resistance' and the default value is 0.075. This is multiplied by the battery count to give the overall internal resistance of the batteries.

## Open Circuit Voltage (OCV)
Open circuit voltage is the voltage produced by the battery before the internal resistance. Using the internal resistance, you can work out the open circuit voltage. Using the examples above:

When discharging 0.8A, the terminal voltage is 313.3V and the internal resistance is 0.47 ohms: OCV 313.3 + 0.8 * 0.47 = 313.7V

When charging at 16A, the terminal volage is 321.2V and the internal resistance is 0.47 ohms: OCV = 321.2 - 16 * 0.47 = 313.7V

Not surprising, the 2 values are the same as they represent the internal cell and the voltage change between charging and discharging is due to the voltage drop across the internal resistance.

OCV is displayed in the log for charge_needed, after the current battery voltage.

## Volt Swing
The open circuit voltage of the battery depends on the level of charge. Volt swing is used to characterise this and is the % change in the battery voltage from 10% SoC to 100% SoC.

For example: recorded voltage at 100% SoC (after balancing) is 321.1V with no current draw (OCVh). recorded voltage at 10% SoC is 311.6V (OCVl), also with no current draw (so we don't need to calculate OCV as the battery voltage = OCV when current is 0).

Volt swing is (OCVh - OCVl) * 200 / (OCVh + OCVl) = (321.1 - 311.6) * 200 / (321.1 + 311.6) = 3.0

The setting for charge_needed() is 'volt_swing' and the default value is 3.0.

## Grid Loss
When charging, the inverter takes in AC power and produces DC power for battery charging. The AC power input is called Grid Consumption Power (RPower in HA) and the DC power output to the battery is Charge Power (Battery Discharge Power in HA). You can check the values for these when the battery is charging from the grid. They vary slightly as the battery charges so I generally choose the mid point:

<img src="https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/efe9ddd4-aeb8-4556-b901-55ddfaa162ff">

In this case, RPower is -5.33kW and Battery Discharge Power is -5.16kW. The discharge loss is the ratio Battery Discharge Power / RPower = 0.97

The setting for charge_needed() is 'grid_loss' and the default value is 0.97.

## PV Loss
When charging from solar, the inverter takes DC power from the solar panels and converts this to a DC voltage suitable for charging the batteries.

The setting for charge_needed() is 'pv_loss' and the default value is 0.95.

## Discharge Loss
When discharging the batteries, the inverter takes DC power from the batteries and converts this to AC.

The setting for charge_needed() is 'discharge_loss' and the default value is 0.97.

## Inverter and BMS Power
Both the inverter and BMS consume power for their operation. This is most evident when the inverter is set to 'force-charge' and it is not producing any power, where the operating power is drawn from the battery. BMS power is also consumed from the batteries when charging and discharging.

The settings for charge_needed() are 'inverter_power' and 'bms_power' respectively. The values are in watts (W) and the defaults are 120W and 50W.