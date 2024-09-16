* Install the X-Dream Software
* Connect the X-Dream Bike
* Install the PostgreSQL software
* (optionally) Restore the user database
* Check in-application video playback and potentially apply workaround

# Installing the X-Dream Software
On the new system, unzip the zip file with the Trixter software.
If "C:\Program Files (x86)" exists, put it there. Otherwise, put it in "C:\Program Files". 
You should end up with the Trixter folder under Program Files (or Program Files (x86))

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/f505f20e-9a41-4ab0-81a1-6f2e1f6bf38c)

Navigate into the "Trixter Additional Apps" folder.
Right click and drag the "XDream Test" executable onto the desktop, and when you release the right mouse button, select "Create Shortcuts Here". 
Do the same for these executables:
* Live\TrixterAppRelease.exe
* Trixter Additional Apps\Diagnostics\TrixterDiagnostics.exe

# Connecting the X-Dream Bike – the Prolific USB-to-Serial COM Port

The X-Dream Bike is connected to the computer by means of a USB cable, but it communicates with the computer using a serial to USB converter, a “Prolific(TM) PL-2303” to be more precise.

In the Trixter\Live folder there is an executable called:
	PL-2303 Driver Installer.exe
![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/92700e89-4765-4abd-98e9-e0ca55293ba4)

Double click file to run it and install the driver.
Once it’s done, navigate to the Device Manager:

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/9d3f6579-6091-4bbd-80f8-f37b3c7b7c66)

Under Ports (COM and LPT) there should now be “Prolific USB-to-Serial Comm Port (COM-x)” where x is a number. This number needs to be 2, but it possibly isn’t.

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/a34d6844-1894-415c-b6b5-bb5dbbd6b45b)

If it does not say COM2, right click the device and select Properties.

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/acf36b4f-38da-49ba-a860-eabff48c2036)

Then configure the port as follows:
![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/e3da07a4-bbd8-4e43-bff8-cd8060b2d15b)

1.	Select the Port Settings tab
2.	Click the Advanced button
3.	Set the COM port number to COM2
4.	Click OK
5.	Set the Bits Per Second to 115200 (the software that uses the port should override this at runtime).
6.	Switch to the Power Management tab:

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/ca0bd41a-cf75-402e-bf1f-51f99c7aa6f6)

7.	Disable "Allow the computer to turn off this device to save power"
8.	Click OK on the properties dialog.

It may warn you that another application has already opened the port or some other error. Ignore this. Do check that other COM ports in under "Ports (COM & LPT)" are not configured to COM2 though – change them to something else or disable them if they are.
Restart the machine and return to the device manager.

## PL2303HXA PHASED OUT SINCE 2012. PLEASE CONTACT YOUR SUPPLIER

A problem you might encounter here is an update of the driver, either automatically by Windows, a person doing it manually, or any driver update utility. This will likely make it stop working. It can look like this:

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/c8fc1fd4-2dc7-4f87-b577-8638fabe1c1d)

To fix this, you need to restore the version of the driver that was supplied with the X-Dream software. To do this, right click the device and select Update driver:

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/7bd03511-72bf-468f-971b-7800d13868b7)

Then "Browse my computer for drivers":

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/264cfd2c-690c-4ac0-a4b7-90aedbc333a6)

Then "Let me pick from a list of available drivers on my computer"

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/50346fc9-5efd-441f-8c3a-8bb86b1df77c)

Select version 3.3.17.203 from the list and click Next.

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/8bc2e814-08bc-4cdf-8dfd-9e3d00ea5a9e)

Hopefully this will be successful. Click the close button.

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/aedd0dd3-61f5-4d76-bf8e-3653c42f057c)

If it does not indicate that it is using COM2

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/99e79b3d-b066-4b45-a38e-ea77c3a39ad1)

you will need to configure it as before. 

At this point, maybe after a restart, you should be able to turn on the X-Bike and use the “XDream Test” console application to show that the X-bike and computer are communicating.

Unfortunately, Windows 10, before very long, will restore the newer driver. For a more permanent solution, see Section “PL2303HXA Driver Support”.

# Installing PostgreSQL

PostgreSQL is database server software that X-Dream uses to manage user data.
Install it from “Live\postgresql-9.1.3-1-windows.exe”

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/cc7931c3-bf09-417b-9c85-6a7b41715526)

If you want you can also download later versions (and 64-bit if you're using 64-bit Windows), but version 10 and beyond are much bigger than version 9.
When prompted for a password for the service account, use “postgres”.

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/720eb2cb-7ecd-4e35-9e1b-655b859f2ba3)

If asked, don’t run Stack Builder.
Locate the PostgreSQL config file in the Trixter installation folder:
     Trixter\Live\pg_hba.conf
Locate the corresponding file in the PostgreSQL installation, e.g.
    C:\Program Files\PostgreSQL\9.1\data\pg_hba.conf
Make a backup copy of this file, and replace it with Trixter\Live\pg_hba.conf
Restart the PC (or just the postgresql service, if you know how to use the Services applet under administrative tools) so that it picks up the configuration changes.

# Restoring the Database (optional)

This is not necessary if you don’t want to transfer user data from another computer.
1.	Double click the shortcut for the TrixterAppRelease executable that you created on the desktop. This should start the X-dream software. At some point between doing this and telling you to press the green button to start, the application creates a new database named trixter" in the PostgreSQL server. 
2.	Exit from the application using Alt-F4.
3.	Find the "pgAdmin III" application:

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/57273bc4-fd78-4ba0-956a-76c74663cee6)

4.	Click down to the trixter database using the password "postgres", right click and select "Restore…"

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/5aede12c-6141-4810-92a7-8449ffedbfb9)

5.	Enter the path to your backup of the database and set the format and rolename options.

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/86a1e604-60a2-4e13-af67-662d8ed07134)

6.	On the "Restore Options #1" tab, enable "Clean before restore"

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/6a9b3b31-5eca-4e06-9356-ffb8e44f4533)

7.	Click "Restore". Look for an exit code of 0.

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/5241b5cb-7552-4ab6-ab4f-3a0c041c624b)

# Diagnostic Applications

There are 2 diagnostic applications supplied.
* The X-Dream Test console application
* The Trixter Diagnostics application.

## The X-Dream Test Console Application

This is a console application that reads the COM2 port and interprets the signal coming from the bike, displaying the numbers in a simple text display:

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/86fc636c-0f5a-414c-866c-083d1a4bee68)

Aside from installing the PL-2303 driver, this console application has no special requirements for installation.

## The Trixter Diagnostics Applications

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/7dabcffa-b04c-4239-b38a-ab816ba7ea65)

This application can be found in the "Trixter Additional Apps\Diagnostics" folder. The executable is TrixterDiagnostics.exe. 
This application requires a registry key in the current user's hive (local machine hive doesn't work).
Create a text file called trixter.reg with the following content:

```
Windows Registry Editor Version 5.00
[HKEY_CURRENT_USER\Software\Trixter]
[HKEY_CURRENT_USER\Software\Trixter\X Dream Biking]
"Trixter Install Path"="C:\\Program Files\\Trixter"
```

Replace the "C:\\Program Files\\Trixter" with the actual path to the Trixter folder, being careful to use double-backslashes. 
Save the file.
Right click the file and select "Merge" and click yes to the dialog boxes asking you to confirm. Windows is typically cautious about letting users do this, because editing the registry can be dangerous. The above script is not dangerous.

# Likely Problem with Modern GPUs

If you're using a common CPU-integrated GPU, e.g. Intel UHD series, you may find that some videos don't display.

For what to check, and how to fix it, see the [workaround](https://github.com/drmason789/trixter-xdream-bike/wiki/7-%E2%80%90-Known-Problems#wmv-playback-blank-video).


