
***
Created by [jvmahon](https://github.com/jvmahon)
***


# I. Installing Homebridge on Windows 10


These instructions were originally written or installing HomeBridge on Windows 10, 64  bit. They should also work for earlier versions of Windows. 

These instructions were originally cut / pasted from here:  [https://github.com/jvmahon/homebridge-homeseer/wiki/Windows-10-Installation](https://github.com/jvmahon/homebridge-homeseer/wiki/Windows-10-Installation). **A more updated version of these instructions may exist at that location so its recommended that you check there for an update!**

** Update Feb. 26-2018 - The instructions should also work on 32-bit windows. Links for downloading 32-bit components have been added.

** There are a number of steps that say to use Windows Command Prompt. **Do NOT try to use Windows PowerShell** instead. The install will fail if Windows PowerShell is used instead of Command Prompt. **

You should perform the following steps using the account that you will use to run HomeBridge.  This is because, by default, certain HomeBridge modules are installed in the logged-in user's account at: C:\Users\ _your user name_ \AppData\Roaming\npm\node_modules and will not be accessible from other Windows accounts. I've found it helpful to set up a specific Windows "user" just for the running of HomeBridge (e.g., set up a new user under the login name "HomeBridge" or something like that, and then do the installation when logged in as that user).

## A.	Install Bonjour SDK for Developers


**UPDATE:  As of May 2018, following updates to version 0.4.46 of hap-nodejs and version 4.42 of homebridge, this step appears to be unnecessary.**


Download and then install Bonjour for Developers 3.0.0.10 from:  (https://developer.apple.com/bonjour/) then select the “Bonjour SDK for Windows” and then “Bonjour SDK for Windows v3.0” to download.
* You’ll need to sign up for a free Apple developer account.
* Bonjour developer SDK sometimes doesn't set its environment variable correctly, so check its installation following instructions below. This is particularly relevant if you see an error saying like "Cannot open include file: 'dns_sd.h':" when you try to do the install at I.E, below.

## B.	Install Nodejs 64-bit
These Windows 64 bit install instructions have been tested with the v8.x.x series of node so its recommended that you use a version in that series or later. Earlier version of NodeJS may work but haven’t been tested.

The latest version of NodeJS appears to work (11.12 as of the last update to this page). You can download it here: https://nodejs.org/


## C.	Install Windows Build Tools
Open a Windows Command Prompt in Administrative mode. To do that, Click on the Windows Menu Bar start icon and start typing "cmd". When you see the application "Command Prompt" appear in the search results, right click on it and choose “Run as Administrator."  Do NOT use Windows PowerShell for this -- for some reason, this step fails if you use PowerShell instead of Command Prompt.

     npm install -g windows-build-tools
Be patient - this one takes a while (about 5 minutes). At times, it will look like nothing is happening or that it may be done installing. If you don’t see the command prompt, just continue to wait. 

## D.	Install OpenSSL 64-bit
Download Open SSL 1.0.pn 64BIT from: https://slproweb.com/download/Win64OpenSSL-1_0_2q.exe   
*  You must use the 1.0.x series of OpenSSL and not use the later 1.1.x series. This is because a library file has been renamed in the 1.1.x versions which causes compile errors during the installation of homebridge.

* During installation of OpenSSL, one of the displayed dialog boxes will ask you where you want to copy the OpenSSL DLLs. Choose the option to copy to “The OpenSSL binaries (/bin) directory”

(32-bit: If installing on 32 bit, download: http://slproweb.com/download/Win32OpenSSL-1_0_2q.exe instead.)

**Note:  Occasionally, OpenSSL is updated which may break the links given above.** If that happens, please post this as an issue so I can update the link. You should be able to find the appropriate OpenSSL at:  https://slproweb.com/products/Win32OpenSSL.html

After installation, the OpenSSL installer will display a screen asking you to make a donation to the developers of OpenSSL. This is normal behavior for this installer and the donation is optional.


## E.	Install Homebridge
You must open a *new" Windows Command Prompt for this step. DO NOT re-use the Windows Command Prompt that you used in Step "C", above. This is because the OpenSLL installation sets certain Windows environmental variables and they won't be recognized until a new Command Prompt is started.

Now install homebridge from a *new* Windows Command Prompt (again, Run as Administrator as explained in 'C", above) using the command:

     npm install -g homebridge

You will likely see a lot of compiler warning messages (yellow text) during this installation. They can be ignored.


## F.	Test Homebridge
Open a new Windows Command Prompt (yes, it must be a newly opened one - don't re-use the prompt from 'C' or 'E') and enter the command:

     homebridge
You should see some text displayed and a QR code. If so, HomeBridge installed correctly.

## G. Install Plugin

Once homebridge is installed, you are ready to install your plugins. 

First, if you used a prior HomeSeer plugin, you must remove it before installing this plugin using, e.g.,:

  npm -g uninstall homebridge-homeseer
  
  npm -g uninstall homebridge-homeseer-plugin

Then, to install this "new" HomeSeer plugin, enter the following command from the Windows Command Prompt:

     npm -g install homebridge-homeseer-plugin-2018

During installation, you may see a number of warning messages displayed in yellow text. You can ignore those.

## H. File Locations
You will now need to create a config.json file for homebridge. By default, this should be placed in the folder:
   c:\users\ _[Your Root User Directory]_ \\.homebridge

# II.	Advice on Common Problems:

## A.	Using OpenSSL Versions  1.1.x instead of 1.0.x

Do not use version 1.1 of OpenSSL!! Version 1.1.x of OpenSSL has renamed certain library files and, as a result, it will cause installation failure.  

## B.	Loss of Data Warning c42444 – Conversion from crypto_int64 to unsigned char
During installation of the “ed25519” module (which is automatically installed during the “npm install -g homebridge) stage, you may get numerous compiler warnings along the lines of:
..\src\ed25519\sc_muladd.c(367): warning C4244: '=': conversion from 'crypto_int64' to 'unsigned char', possible loss of data [C:\Users\XXXXX\AppData\Roaming\npm\node_modules\ed25519\build\ed25519.vcxproj]
 
These warnings are generated by the MicroSoft VisualStudio compiler and can be ignored.

## C.	Bonjour SDK Is missing / Can’t Open Include File “dns_sd.h” 

See Section I.A, above. This issue may now have "gone away" as the Bonjour SDK now appears unnecessary. Further testing is being conducted to confirm this.

If you get a “fatal error C1083: Cannot open include fine: ‘dnssd.h’” message during the “npm -g install homebridge” stage (Section I.E, above), it may be a Bonjour SDK install error. Occasionally, the Bonjour Developer SDK fails to set its environment variable correctly. To check this:
1. 	From a Windows "cmd" window, enter the command "SET BONJOUR_SDK_HOME"
2. 	Windows should now display the BONJOUR_SDK_HOME environment variable showing the path to the BONJOUR developer SDK.
3. 	Does it match the path to where you have installed Bonjour? Typically, you should see the following (which is where the Bonjour Developer SDK should be installed):
BONJOUR_SDK_HOME=C:\Program Files\Bonjour SDK\
4. 	If the path points to the "D:" drive or somewhere else, then you need to manually set/fix the environment variable.
5. 	To set / fix the variable, from the "Control Panel" search for "Environment". Then Click "Edit System Environment Variables"
6. 	The "System Properties" dialog box will appear with the "Advanced" tab selected. From that dialog, select the "Environmental Variables" button.
7. 	In the "System variables" section, edit / create the "BONJOUR_SDK_HOME" variable and set it to "C:\Program Files\Bonjour SDK"


