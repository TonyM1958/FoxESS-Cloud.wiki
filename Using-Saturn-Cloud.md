This page describes how to setup a scheduled job to run in [SaturnCloud](https://saturncloud.io/) and provides scripts for configuring and setting battery charge times and uploading data to PV Output.

## Register your account and Login

Go to [SaturnCloud](https://saturncloud.io/) and register for a free Saturn Cloud Hosted account. You will recieve up to 150 hours of compute time per month and can link your exiting Google or Github accounts or create a new account.

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/44400d35-9389-42d0-9afa-42bd1e0f6055)

## Add your secrets

You can store personal information using the Secrets store in your account. This information is not shared with anyone else but can be made available when you run a scheduled job so it can do things like login to the Fox ESS Cloud account to retrieve data or update inverter settings.

Each secret has an upper case name and a parameter value must be enclosed in double quotes. You add Secrets by clicking on 'Secrets' in your account menu bar and then clicking 'New', entering the name and value and then clicking 'Add'. Add the following secrets:

+ **FOX_USERNAME** - the name you use to login to your Fox ESS account. The value must be in double quotes e.g. "\<your username\>"
+ **FOX_PASSWORD** - the password you use to login to your Fox ESS account e.g. "\<your password\>"
+ **FOX_DEVICE_SN** - the serial number of your inverter e.g. "\<your serial number\>"
+ **PV_API_KEY** - the API key created to allow data to be uploaded to your account in pvoutput.org e.g. "\<your api key\>"
+ **PV_SYSTEM_ID** - the System ID for your PV output data e.g. "\<your system id\>"

These are optional:
+ **SOLCAST_API_KEY** - the API key to access forecast data from the solcast.com account e.g. "\<your api key\>"

When you have finished, your Secrets should look like this:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/579276b8-642d-44ae-b6fb-313cb3ceb97e)


## Create a New Job

Click on 'Resources' in your account and you will see the following options:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/ccfaaae9-942c-4805-90d0-843a801ff8fc)

Click on New Job and then click 'Start from a recipe'. Go to [this page](https://github.com/TonyM1958/FoxESS-Cloud/blob/main/foxess-job-recipe.json) and click 'copy raw file' (icon in the top right hand corner with 2 boxes) and then paste this (ctrl+V) in the Recipe window and click 'Create'.

You should now be able to access the job in your Resource and see the overview:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/eec199c0-467c-427c-85c8-4b7fa34044e6)

Click 'Edit' and review the section 'Environment Variables':

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/353f96dd-6d83-44dc-af83-8223244d2522)

You can edit any of these variables to configure the job for your system:
+ PV1 / PV2 are solar array settings for forecast.solar. These settings are explained [here](). You can update these settings or remove these variables if you don't want to use forecast.solar
+ TARIFF_PARAMS are the parameters for set_tariff(). These parameters are explained [here]()
+ CHARGE_PARAMS are the parameters for charge_needed(). These parameters are explained [here]()

If you have updated your environment variables, click 'Save' to save your changes and return to the Overview page.

Move the slider by 'Schedule' to On and click 'Start'. After a few minutes, the job should complete and look like this:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/b1274745-cb56-4044-9f00-462ddf7db0d6)

You can click on 'Logs' and expand the main entry to see what happened:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/0c7a5d97-5fe9-425e-9e0b-5d36eca29be6)

If there is a fault, check your username and password are setup correctly in your Secrets.

## What does the job do?

The job is scheduled to run at 7am, 12 noon, 5pm and 9pm at 5 minutes past the hour (note that times in Saturn Cloud are GMT, so the run times will be 1 hour later during BST). When the job runs, it will:

+ download your complete generation data for yesterday and upload this to PV Ouptut
+ download your partial generation data for today and uploads this to PV Output
+ it will check your battery charge and your consumption and work out if you need to enable charge from grid for tomorrow. You can alter the settings via CHARGE_PARAMS (see below)

## Setting Charge Parameters

If you go to Resources and click on the job foxess, there is an 'Edit' button in the top right hand corner. Click this and you will see Overview, Schedule and Environment settings for your job. Under Environment, there is a section Environment Variables:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/75964e26-3abc-497f-a799-c74eb6e3f59f)

You can alter the settings here to change how charge_needed() works.

**TARIFF** configures the time windows where you get access to cheap rate energy for battery charging. You can use the following values:
+ octopus_flux: charging from 02:00 to 05:00
+ intelligent_octopus: charging from 23.30 to 05.30
+ octopus_cosy: charging from 04:00 to 07:00
+ octopus_go: charging from 00:30 to 04:30.

**CHARGE_PARAMS** configures charge_needed:
+ update_settings: setting this to 1 will allow charge_needed to change the charge settings of your inverter. No changes will be made if this parameter is set to 0
+ force_charge: setting this parameter to 1 will enable charge from grid or force charge across all of your tariff charging time window. This ensures your battery does not discharge during your cheap rate period if, for example, you are charging an EV at the same time. If set to 0, your house will be supplied from the battery once charging is complete
+ charge_power: this setting tells charge_needed about any charging limits you may have set. By default, charge_needed will work out how long to enable charging based on the charge power of your inverter model e.g. H1-6.0-E has a charge_power of 6.0kW. If you specifically limit charging (by reducing the Max Charge Current setting on the inverter) you will need to set charge_power appropriately to allow the correct time for charging. For example, if you have limited charge current to 13A and your battery voltage is 308v, the max charge power would be 4kW.

After you have made changes, click the 'Save' button at the bottom of the page.

You can test your changes by going to Overview and clicking 'Start'.


# Troubleshooting

## Syntax Error
This happens if a parameter or secret is not configured correctly. Please ensure all of the values you entered for your Secrets are contained in double quotes.

### Time-out error accessing Fox ESS cloud
This happens becasue access to the internet for jobs running under free accounts is blocked. Email support@saturncloud.io and ask them to unblock the following URLs:

```
https://www.foxesscloud.com/*
https://pvoutput.org/*
https://api.solcast.com.au/*
https://api.octopus.energy//*
```
