Worked example of how I calculate system payback and return on investment (ROI).

## Inverter Data

If you look in the Fox ESS app or web site and look at your Analysis Statistics, you will see Total. These are the values your inverter energy counters have registered since it was installed:
<br><br>
<img width="480" alt="fox values" src="https://github.com/user-attachments/assets/fb4453e3-922a-4c26-b078-670b0bd9a379" />
<br><br>
I also track the data via Home Assistant, so I can use the values I get there to validate these numbers:
<br><br>
<img width="420" alt="ha values" src="https://github.com/user-attachments/assets/c918758c-17b2-4706-a26e-5e6cd3033476" />
<br><br>
The numbers I am interested in are:
+ <b>Imported:</b> 7.90MWh used to date.
+ <b>Exported:</b> 4.95MWh exported to date.
+ <b>Consumed:</b> consumption (measured by Home Assistant) is 16.75MWh and the number reported by Fox is 18.10MWh. This is because the Fox data is calculated and includes system losses of 1.35MWh, giving an overall system efficiency of 92.5%. If you only have the number from the Fox web site, multiple by 0.925 to allow for these losses.

<i>Note: if your solar is AC coupled, the load energy provided by Fox ESS may not show what you consumed correctly.</i>

## Payback
If I didn't have solar and battery, I would have consumed 16.75MWh. Using a standard variable tariff, this would have cost around 26p / kWh so my import cost to date would have been £4,355.

Using a smart tariff and solar:
+ my import was 7.90MWh and most of this was off-peak rate at 8.5p/kWh so my actual import cost was £671.50.
+ my export of 4.95MWh was at around 14p/kWh so I have been credited £693.

Overall, my pay back to date is £4355 - £671.50 + £693 = <b>£4,376.5</b>

<i>You can make this a lot more complicated by trying to allow for changes in tariff but then you should allow for inflation, cost of money etc. For simplicity, just work out the payback using today's typical prices.</i>

## Return on investment
My system has been installed for 1,162 days and the cost including installation and VAT was £11,995.

The payback to date is £4,376.5 or an average of £3.77 per day. Recouping the original cost will take 3,184 days (8 years, 9 months).

## Self Sufficiency
While you are looking at the data, why not work out your self sufficiency. There are 2 versions:

+ <b>Absolute Self Sufficiency:</b> is based on what you imported and consumed. In this case, it's 1 - 7.90 / 16.75 = <b>52.8%</b>
+ <b>Net Self Sufficiency:</b> takes account of what you also exported, on the basis that this offsets what you imported. This is 1 - (7.90 - 4.95) / 16.75 = <b>82.4%</b>
