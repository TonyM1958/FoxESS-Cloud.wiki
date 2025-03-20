This page contains additional information about Fox energy reporting, also referred to as Stats.

## Variables

The API supports the following variables:

* generation (Generation) - this is the energy output from the inverter (different to solar generation).
* feedin (Grid Export) - this is the energy sent back to the grid as measured by the CT clamp or meter.
* loads (Consumption) - this is the energy consumed by the house.
* gridConsumption (Grid Import) - this is the energy taken from the grid as measured by the CT clamp or meter.
* chargeEnergyTotal (Battery Charge) - this is the energy sent to the battery by the inverter (measured at the inverter Bat output).
* dischargeEnergyTotal (Battery Discharge) - this is the energy taken from the battery by the inverter (measured at the inverter Bat input).
* PVEnergyTotal (PV Yield) - this is the energy received by the inverter from the PV inputs.

## Energy Counters

Each of the variables corresponds to an energy counter maintained by the inverter. For solar inverters, the only counter is Generation. For hybrid inverters, there is a full set of counters.

There are 2 sets of counters - today and total. The today counters reset to 0 at midnight each day, while the total counters start at 0 when the inverter is installed (or the counters are manually reset). They count up in increments of 0.1kWh.

You can access all of these counters via Modbus (where available).

## Fox Cloud Processing

Fox cloud records the values of the total energy counters every 5 minutes and uses these values to derrive the energy stats available via the API and shown in their app and web site. Queries for this data can span various intervals:

* day - the API returns 24 values, one for each hour of the day.
* month - the API returns up to 31 values, one for each day of the month.
* year - the API returns 12 values, one for each month of the year.

In addition to this, this library supports query by week - this returns and summarises the data over 7 days, using the 
