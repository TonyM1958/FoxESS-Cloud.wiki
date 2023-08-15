This page explains how you can get data from Fox ESS Cloud and create data for PV Output.org using Google Drive and Colaboratory. All you will need is a Google account.

## Download and edit files

Download these files from this repository:
+ [foxess.py](https://github.com/TonyM1958/FoxESS-Cloud/blob/main/foxess.py)
+ [template_private.py](https://github.com/TonyM1958/FoxESS-Cloud/blob/main/template_private.py)
+ [pvoutput.ipynb](https://github.com/TonyM1958/FoxESS-Cloud/blob/main/pvoutput.ipynb)

Rename 'template_private.py' to 'private.py' and edit the file. It should looks like this:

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
+ create a new API key
+ Under Registered System, make a note of your System Id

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

Open your Google Drive and drag and drop the file 'pvoutput.ipynb' to it.

Click on the file, click the 3 dots and select Open With, Google Colaboratory

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/dcbfac9f-cb4d-442d-a48a-2885c73998a8)

You see this screen:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/bd03d5a6-6568-4f7e-8a1a-35f541649dec)

Click the folder icon (shown orange above) to open the file browser. Drag and drop your 'foxess.py' and 'private.py' file to the blank space. Your screen should now look like this:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/98887620-15fc-4f5b-a85d-22bd7ea028c8)

You can now close the file browser by clicking on the folder again.

Save your file using the Colaboratory menu: File, Save or Ctrl+S

Run the code in the first cell by clicking the 'play' button or clicking on the cell and pressing Shift+Enter. If there are no errors, you now have a working environment that can access your Fox Cloud data. If there are errors, check the trouble shooting information below.

## Select your Inverter

The next cell connects to your inverter:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/008c87ec-7841-41ac-83ee-9ed34c2ea00c)

If you run this cell, it should connect and display the information returned from the Fox Cloud. If you get an error, check your username and password.

If you more than 1 inverter, the system will show a list of the inverters it finds. Edit the cell to add the serial number of the inverter you want to get data from, like this and then run the cell again:

```
f.get_device(sn='<your serial numbers>')
```

If you want, you can supress the output by changing the cell to:

```
result = f.get_device(sn='<your serial numbers>')
```

## Get CSV upload data for PV Output

The next cell will get data in CSV format that you can upload to PV output:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/a439ece6-9811-4bd2-a741-3475d2b89b0e)

Before running, you should edit the start date. The day your inverter was installed is a good place to start. The format of the date must be 'YYYY-MM-DD'. If you then run this cell, it should return data for each day from the start date.

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/07730d49-62d7-43f5-b41e-9cf9b26387fa)

If you want to get more data, change the limit - you can get data for up to 200 days if you wish - although this will take some time.

The results can be copied into the PV Output CSV Upload tool, using these settings:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/21459cdc-a943-4e9d-a204-7efd45a422d8)

There is a limit of 1 CSV upload every 5 minutes so, if you try to upload again, you may be told to try again in a few minutes.


## Upload Daily data

The last cell in the notebook allows you to directly upload data to PV Output. There is a rate limit, so you can only do a few days at a time.

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/5a542cb9-c969-49e0-b14b-184d16ec5285)

If you run this cell, by default, it will upload data for yesterday.


## Troubleshooting

+ If there is a problem logging in to Fox Cloud or PV Output, check your have the correct credentials
+ If there is a python error running the scripts, you can restart Colaboratory from the top menu: Runtine, Restart runtime
+ If Google drops your runtime environment, you loose the files foxess.py and private.py. Just drag and drop them again and restart