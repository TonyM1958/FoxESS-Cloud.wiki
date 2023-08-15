This page explains how you can run this code using Google Drive and Colaboratory. To access these, all you will need is a Google account.

## Step 1 - copy and edit files

Create a folder and download these files from this repository:
+ foxess.py
+ template_private.py
+ pvoutput.ipynb

Rename the file 'template_private.py' to 'private.py' and edit the file. It looks like this:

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
