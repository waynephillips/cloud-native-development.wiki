This script will:
*  Install or update to SAPGUI 7.40
*  Update all versions of the SAPGUI with all of the latest Dow SAP system definitions.

Dow EWS:
The saplogon ini updates (system definitions) go out to all users globally every Thursday at 1pm local time.
It is possible that due to the lead time required to incorporate updates in the push from the shelf, it may contain outdated definitions.
If you encounter any issue after a Thursday push, follow the instructions below to get the latest definitions or latest SAPGUI.

Manual steps for forcing an update or upgrade:
Note: Most of the install runs in the background. You will see an Internet Explorer progress window.
Important: If asked to log into downeavm061, you MUST format your userid as DOW\userid Passwords will not be echoed back to the screen - so type carefully (and press enter after entering your password).
Throughout the script, read and follow the prompts given.

1.  Shutdown NWBC (if installed), SAPGUI, and Saplogon if they are running.
2.  Run [install.1.bat](https://github.com/ChicagoDMC/development/blob/master/docs/sap/install.1.bat)
A Command Window will open and run for a minute, describing the next steps (which are also detailed below).
3.  Press any key once the Command window has completed its work, and the Command window will close.
If you get a UAC prompt asking for permission to copy a file, or run a file - Select YES or OK.
    *  If for some reason you don't have access to the server that the files are located, you can retrieve install.2.vbs from [here](https://github.com/ChicagoDMC/development/blob/master/docs/sap)
4.  Then right click and RUN AS ADMINISTRATOR the file on your Desktop named  "install.2.vbs"
If you do not have Run as Administrator as an option, then run "run.as.admin.reg" from your Desktop, and try again.
Run as administrator:


Script will begin and you will see:


A progress bar using Internet Explorer will open and increase to 100% during the install:


If the script detects your SAPGUI is out of date, it will run the SAPGUI upgrader.
This may take an additional 30 minutes.


This shows a successful install. Reboot if instructed too.



Access the SAPGUI from the START menu:
Dow EWS:           START -> All Programs -> SAP Front End - > ALL Systems SSO
NON-EWS:          START -> All Programs -> SAP Front End - > ALL Systems NON-SSO

If you still encounter issues after running this script:
DOW Users:       Open an ISM ticket with the GSD for "C-DOW-SAP-R3-TECH".
Sadara Users:    Open a Sadara QC defect to "team_basis".
