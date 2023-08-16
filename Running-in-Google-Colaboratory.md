This page explains how you can get data from Fox ESS Cloud and create data for PV Output using Google Drive and Colaboratory. All you will need is a Google account (and your login details for Fox ESS Cloud and PV Output).

Before you generate upload data, setup your account on pvoutput.org and configure your system - this is described [here](https://github.com/TonyM1958/HA-FoxESS-Modbus/wiki/PV-Output). As you are loading data that is split by time of use (TOU), you should go to Settings, select your System, Edit, Additional Settings and configure your Energy Tariff by setting your Debit Rates, Credit Rates and Time Periods before you upload data:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/83069f27-2ef3-4478-b539-a67920d99cc3)


## Download and edit files

Download the following files from this repository by clicking each link and then clicking the download button (the tray with a down arrow in the top right hand corner of the page). Use the back button to return here:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/2e0db8fc-1386-44d0-8406-648a9d4f985a)

+ [foxess.py](https://github.com/TonyM1958/FoxESS-Cloud/blob/main/foxess.py)
+ [template_private.py](https://github.com/TonyM1958/FoxESS-Cloud/blob/main/template_private.py)
+ [pvoutput.ipynb](https://github.com/TonyM1958/FoxESS-Cloud/blob/main/pvoutput.ipynb)

The files will be in your downloads. Open your downloads folder and rename 'template_private.py' to 'private.py' and edit the file. It should looks like this:

```
# Fox cloud login
username = "<your username>"
password = "<your username>"

# pvoutput.org credentials
api_key = "<your api key>"
system_id = "<your system id>"
```

Enter the username and password you use for the Fox app where it says \<your username\> and \<your password\>.

Login to pvoutput.org and go to the Settings page

+ Under API, set API Access to Enabled
+ create a new API key (or copy the existing key if you already have one)
+ Under Registered Systems, make a note of your System Id

Enter your API key and System Id in private.py, where it says \<your api key\> and \<your system id\>.

The file now looks like this

```
# Fox cloud login
username = "User123456"
password = "myDog'sName"

# pvoutput.org credentials
api_key = "b7c816b3c0c1bd8cea7426f84d7e9e91........"
system_id = "100123"
```

## Setup Colaboratory

Open your Google Drive and drag and drop the file 'pvoutput.ipynb' to it. You can create a folder if you wish but you won't need to add any other files to get started.

Click on the file, click the 3 dots and select Open With, Google Colaboratory

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/dcbfac9f-cb4d-442d-a48a-2885c73998a8)

You see this screen:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/bd03d5a6-6568-4f7e-8a1a-35f541649dec)

Click the folder icon (shown orange above) to open the file browser. Drag and drop your 'foxess.py' and 'private.py' files into the blank space. Your screen should now look like this:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/98887620-15fc-4f5b-a85d-22bd7ea028c8)

You can now close the file browser by clicking on the folder again.

Save your file using the Colaboratory menu: File, Save or Ctrl+S

Run the code in the first cell by clicking the 'play' button or clicking on the cell and pressing Shift+Enter. If there are no errors, you now have a working environment that can access your Fox Cloud data. If there are errors, check the trouble shooting information below.

## Select your Inverter

The next cell connects to your inverter:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/008c87ec-7841-41ac-83ee-9ed34c2ea00c)

If you run this cell, it should connect and display the information returned from the Fox Cloud. If you get an error, check your username and password.

If you have more than 1 inverter, the system will show a list of the inverters it finds in your account. Edit the cell to add the serial number of the inverter you want to get data from, shown below and run the cell again:

```
f.get_device(sn='<your serial numbers>')
```

If you wantto supress the output, you can edit the cell like this to assign the result to a local variable instead of sending it to the cell output:

```
result = f.get_device(sn='<your serial numbers>')
```

## Generate CSV upload data for PV Output

Running the next cell will generate data in CSV format that you can upload to PV output:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/a439ece6-9811-4bd2-a741-3475d2b89b0e)

Before running, you should edit the start date. The day your inverter was installed is a good place to start. The format of the date must be 'YYYY-MM-DD'. If you then run this cell, it should return data for each day from the start date.

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/07730d49-62d7-43f5-b41e-9cf9b26387fa)

If you want to get more data, change the limit - you can get data for up to 200 days if you wish - although this will take some time.

The results can be copied (select the lines you want from the cell output and press ctrl+C) and pasted into the PV Output CSV Upload tool text window (click in the window and press ctrl+V). You must use these settings to match the data format:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/21459cdc-a943-4e9d-a204-7efd45a422d8)

After you copy and upload some data, you can edit the cell data and re-run it to generate more data for upload. PV Output has a limit of 1 CSV upload every 5 minutes so, if you try to upload again, you may be told to try again in a few minutes. You can generate and upload up to 200 days at a time by changing or removing the limit parameter (where it says limit=10). For example:

```
start_date = '2023-01-01'
end_date = None
for d in f.date_list(start_date, end_date):
    print(f.get_pvoutput(d, tou=1))
```

Will generate up to 200 days of data starting on the 1st January 2023.

## Upload Daily data

The last cell in the notebook generates data for a day and uploads it directly to PV Output. There is a rate limit, so you can only do a few days at a time before the PV Output API starts to reject your uploads.

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/5a542cb9-c969-49e0-b14b-184d16ec5285)

If you run this cell, by default, it will upload data for yesterday but you can add the parameter d='YYYY-MM-DD' to upload data for a specific day if you wish.


## Troubleshooting

+ If there is a problem logging in to Fox Cloud or PV Output, check your have the correct credentials
+ If there is a python error running the scripts (such as name 'f' is not defined), restart Colaboratory from the top menu: Runtine, Restart runtime and then re-run the first cell to re-initialise the environment
+ Google will drop your runtime environment if you don't use it for a while. If this happens, the files foxess.py and private.py will disappear from the environment. Go to the Colaboratory file browser to check they are there. If they are missing, just drop your downloaded / edited copies into the folder again and restart your runtime abd re-initialise