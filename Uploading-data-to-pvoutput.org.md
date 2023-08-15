This page explains how you can get data from Fox ESS Cloud and send it to PV Output using Google Drive and Colaboratory. All you will need is a Google account.

## Step 1 - copy and edit files

Download these files from this repository:
+ foxess.py
+ template_private.py
+ pvoutput.ipynb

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

## Step 2 - Setup Colaboratory

Open your Google Drive and drag and drop the 'pvoutput.ipynb' to it.

Click on the file, click the 3 dots and select Open With, Google Colaboratory

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/dcbfac9f-cb4d-442d-a48a-2885c73998a8)

You see this screen:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/bd03d5a6-6568-4f7e-8a1a-35f541649dec)

Click the folder icon (shown orange above) to open the file browser. Drag and drop the files 'foxess.py' and 'private.py' into the blank space. Your screen should now look like this:

![image](https://github.com/TonyM1958/FoxESS-Cloud/assets/63789168/98887620-15fc-4f5b-a85d-22bd7ea028c8)

You can now close the file browser by clicking on the folder again.

Run the code in the first cell by clicking the 'play' button. If there are no errors, you now have a working environment that can access your Fox Cloud data and the system is displaying information about your inverter.

If you more than 1 inverter, the system will show a list of the inverters it finds. Edit the script with the serial number of the inverter you want to get data from, like this and run the cell again:

```
f.get_device(sn='65BH602026EB004'
```

