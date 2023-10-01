# WMV Playback

Although the simulation can be used for its purpose on a PC other than the original, there are a number of wmv (Windows Media Video) files included that the X-Dream software tries to play at various points. E.g. 
•	When the application starts, and is displaying the X-Dream logo, if left alone it will start playing the wmv videos from the Live\Movies\AttractVideos folder (advertising).
•	When a new tier is reached in the simulation, it plays wmv videos from the Live\Movies\TierCompletion folder (the spinning trophy cup).

As far as the author knows, on hardware other than the original Dell PCs, X-dream app displays these files with blank (blue) video and working audio. These files play okay in video applications such as Windows Media Player, just not in the X-Dream application itself.

There's a DirectX wrapper called [dgVoodoo2](https://github.com/dege-diosg/dgVoodoo2/releases) that will make these videos display correctly in the application.

Download and extract the archive, and copy these files to the directory where you have TrixterAppRelease.exe:

```
MS\x86\D3D8.dll
MS\x86\D3D9.dll
MS\x86\D3Dlmm.dll
MS\x86\DDraw.dll
dgVoodoo.conf
dgVoodooCpl.exe
```

dgVoodooCpl.exe will need read/write access to the file dgVoodoo.conf, so alter the .conf file's permissions or run dgVoodooCpl.exe as an administrator. Run dgVoodooCpl.exe to edit the settings.
On the DirectX tab, ensure that the selected video card is "dgVoodoo Virtual 3D Accelerated Card" with 512MB RAM.  Others have been observed to have problems.

This has been observed to work on Intel HD, Intel HD 400, and Intel UHD 630 adapters.

## Workaround

Know when to press the green button and when such a time arises, press it.


# PL2303HXA Driver Support

Unfortunately, Windows 10 keeps reverting to the newer PL2303 driver which doesn’t support the PL2303HXA chip in the X-Bike

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/a0f35e6c-f598-41fd-9c77-2f990d410ebc)

According to internet hearsay, due to fake PL2303 chips on the market, Prolific dropped support for their older chips from their modern drivers. A solution is to force the use of an older driver, as has been specified in an earlier section.
To stop Windows 10 from updating the driver for a specific device, you can apply some registry settings. In Windows 10 Professional, Enterprise and Educational editions, you can use gpedit.msc to edit group policy, and in all of those AND Home Edition you can make the resulting changes in the registry directly.

Copy the following text into a text file on the computer’s desktop and rename the file to pl2303.reg:

```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions]
"DenyDeviceIDs"=dword:00000001
"DenyDeviceIDsRetroactive"=dword:00000000

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions\DenyDeviceIDs]
"1"="USB\\VID_067B&PID_2303&REV_0300"
"2"="USB\\VID_067B&PID_2303"
```

On a home computer, this is likely to be alright. However, there are some things you need to check.

1.	Check the Hardware IDs
2.	Check for a pre-existing Device Installation Restriction Policy
3.	Confirm the working PL2303 driver is installed
4.	Merge the pl2303.reg file

## Check the Hardware IDs

Are the hardware IDs (USB\\VID_067B&PID_2303&REV_0300 and USB\\VID_067B&PID_2303) correct for this particular X-Bike?

Locate the Prolific USB to Serial Comm Port in Device Manager, right click it, and select Properties. 
Go to the Details tab, and select the Hardware IDs property. The values should match the list in the reg file you’ve created. If they don’t, click them in the Value list with the right mouse button, select and copy and paste them into the pl2303.reg file in your text editor.

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/c69f8d60-48cb-40a3-92c1-3eebf2cf0b98)

## Check for a Pre-existing Device Installation Restriction Policy

If you simply merge the pl2303.reg file into the registry, you may overwrite an existing policy that has been set up by some other process, e.g. by Group Policy. You need to avoid this.

To determine if there is an existing policy in place, do the following:

Open regedit (WindowsKey-R, then enter regedit)

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/e3a5e68b-dfb0-4635-bdcf-397189c9cbb2)

Navigate as far as you can go to this key:
 HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions\DenyDeviceIDs
It most likely isn’t there, and you will only be able to go as far as HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows
![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/0c319f72-bd44-4c63-bb3b-1f17537698ed)

If this key is not present, there’s no need to proceed any further.

If the key is present, you’re going to need to interpret what’s already there and decide what to do.
If it appears as above, i.e. with the correct hardware IDs listed under DenyDeviceIDs, and under Restrictions:
DenyDeviceIDs set to 1
DenyDeviceIDsRetroactive set to 0

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/61000399-41cc-4ca0-ab89-d357432ab60a)

then it’s already set up and you don’t need to do anything other than confirm the working PL2303 driver is installed (next section).

Otherwise, you’re going to have to merge the changes into the existing set. 
You must have DenyDeviceIDs set to 1 for the policy to work.
You must have DenyDeviceIDsRetroactive set to 0 or not present to prevent Windows from removing the existing device with the older, working driver.

If these are already set to something else, you will be interfering with existing configuration and it is up to you what you do with it.
You will need to renumber the hardware ids in your pl2303.reg file so they don’t overwrite the devices that are already listed under the DenyDeviceIDs key.

Make a backup of the DeviceInstall key by right clicking and selecting Export. You might need this later.

## Confirm the working PL2303 driver is installed

In Device Manager, it should look like this:

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/8812c7df-523b-4965-b897-738589c5eacd)
and not this:
![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/16dc0e7b-8c48-4047-97a8-415cf3e1d526)
If it’s wrong, follow the instructions earlier in the document to make it right.

## Merge the pl2303.reg file
Right click the pl2303.reg file and select Merge. Click yes to approve the change:
![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/726d08a6-58b2-4a74-9c26-8e42fa7eacd7)

And Yes to the warning:

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/c86a7e3a-3f63-44c1-8980-0d5aad5cd9a8)
If you then navigate to HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions you should see the new items. 
Firstly, the DenyDeviceIDs name under the Restrictions key. Its value of 1 indicates that denying the listed device IDs is enabled. You can change this to 0 to turn it off. 
![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/1ea8ca81-6f8d-4da5-aa71-48de09af7323)
The name value pair DenyDeviceIDsRetroactive indicates if the policy should be applied to devices that are already installed. This must be disabled (0), or the X-Bike won’t even work with the right device driver:
![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/bfd11196-fd18-4f51-b951-7ccc5c81a07d)

The X-Bike’s internal PL2303’s hardware IDs are listed under the DenyDeviceIDs key in name/value pairs of increasing integer number (1,2,..)

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/f75eb760-b6f4-4d59-bd30-27a907d50078)

Configured this way, Windows 10 should not try to update the driver. This effectively tells Windows, if one of these devices is plugged in, if it’s not installed already, don’t install it (i.e. do recognise that it’s there, but don’t connect it to the operating system by way of a driver). 

This way, because the PL2303 with the old driver is already installed, Windows 10 accepts it and doesn’t (shouldn’t) try to adjust it.

If something changes the DenyDeviceIDsRetroactive value to 1, Windows will apply the policy to the existing device installation as well, and the device will stop working.

## Caveats
This configuration can fail for various reasons, e.g.
* PL2303 (X-Bike) is plugged into a different USB socket
* The configured registry entries are reconfigured by another process, e.g. Group Policy
* A user manually updating the driver



