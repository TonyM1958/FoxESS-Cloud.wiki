It's useful to work out some of the parameters for your battery as this helps to determine the losses you might get when charging / discharging. Here are some examples:

## Battery Resistance
The battery can be modelled as an ideal battery cell (with an open circuit voltage or OCV) and an internal resistance.

Here's how you can work out the internal resistance using the Battery Voltage (InvBatVolt) and Battery Current (InvBatCurrent). Find the time when the battery started charging from the grid:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/eb4e88bf-c190-41e5-ba1f-c6c3614bd2ff)

The battery current changes from 08.A to -16A, so the current change is 16.8A. The voltage changes from 313.3V to 321.2V due to the change in current, giving a voltage change of 7.9V. As no charge has been added to the battery, this change represents the change in terminal voltage due to the internal resistance. The battery internal resistance is dV/dI (change in voltage / change in resistance).

In this example, the effective internal resistance of the battery is 7.9 / 16.8  = 0.47 ohms.

## Open Circuit Voltage (OCV)
Open circuit voltage is the voltage produced by the battery before the internal resistance. Using the internal resistance, you can work out the open circuit voltage. Using the examples above:

When discharging 0.8A, the terminal voltage is 313.3V and the internal resistance is 0.47 ohms: OCV 313.3 + 0.8 * 0.47 = 313.7V

When charging at 16A, the terminal volage is 321.2V and the internal resistance is 0.47 ohms: OCV = 321.2 - 16 * 0.47 = 313.7V

Not surprising, the 2 values are the same as they represent the internal cell and the voltage change between charging and discharging is due to the voltage drop across the internal resistance.