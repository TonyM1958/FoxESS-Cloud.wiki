Worked example of how I might calculate payback.

## Inverter Data

If I go to the Fox ESS web site and look under Analysis and select Total, I can  see the energy values for my inverter since it was installed:
<br><br>
<img width="480" alt="fox values" src="https://github.com/user-attachments/assets/fb4453e3-922a-4c26-b078-670b0bd9a379" />
<br><br>
I also track the data via Home Assistant, so I can use the values I get there to validate these numbers:
<br><br>
<img width="420" alt="ha values" src="https://github.com/user-attachments/assets/c918758c-17b2-4706-a26e-5e6cd3033476" />
<br><br>
The numbers I am interested in are:
+ <b>Grid Import:</b> 7.90MWh used to date.
+ <b>Grid Export:</b> 4.95MWh exported to date.
+ <b>Consumed:<b> consumption (measured by Home Assistant) is 16.75MWh and the number reported by Fox is 18.10. This is because the Fox data is calculated and includes system losses of 1.35MWh, giving an overall system efficiency of 92.5%. If you only have the number from the Fox web site, multiple by 0.925 to allow for these losses.

## Pay Back
If I didn't have solar and battery, I would have consumed 16.75MWh. Using a standard variable tariff, this would have cost around 26p / kWh so my import cost to date would have been £4,355.

However, using a smart tariff and solar, my actual import was 7.90MWh and most of this was during the off-peak rate of 8.5p/kWh so my actual import cost was £671.50.

I also have been paid for exporting 4.95MWh and get paid around 14p/kWh so have been credited £693.

Overall, my pay back to date is £4355 - £671.50 + £693 = £4,376.5