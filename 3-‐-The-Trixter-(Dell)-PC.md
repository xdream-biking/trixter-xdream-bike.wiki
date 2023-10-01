# Getting the Software Off a Trixter/Dell PC

- Copy the Trixter Software and Test Application
- Export the PostgreSQL database using its backup feature.

This section suggests to use a USB Flash Drive to copy the files off the PC. An 8GB drive should suffice.

Please note these instructions are for the X-Dream 3 software associated with the X-Dream V1 bike, not the software associated with the X-Dream V2 bike which has a lot more in it (>50 Gb).

## The Trixter Software and Test Application

1. Copy the "XDream Test.exe" console application from the desktop to the "Trixter Additional Apps" folder.
2. Zip the Trixter folder (right-click, send to compressed folder)… 

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/14814226-e226-47f3-b7ca-e797e3bf7abd)

Windows won’t allow this; you’ll be prompted to create it on the desktop instead. Click Yes.

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/497a0387-8917-4b1b-988f-7f9a74b9ed65)

## Exporting the PostgreSQL Database

This is not strictly necessary. If you don’t want to copy the user data, skip this step. The X-Dream software will simply create a blank database on the new system.
1. From the Start Menu, locate PostgreSQL 9.1 and start the "pgAdmin III" application
2. In the Object Browser, click into the server using the password "postgres":

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/0127dd16-4f5e-49f4-a386-4bb2a11e0f9d)

3. Click down to the trixter database, right click and select "Backup…"

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/62f8ae84-213a-4fe4-858f-36bc7a12a1e7)

4. Enter a file name to backup to, and the format, encoding and rolename options

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/8fbb94d9-aa2d-48f5-987b-49df2ec3e06b)

5. Make sure all the objects are checked on the Objects tab:

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/64fc3053-21ae-40c3-9b45-93a723ace45f)

6. Click the Backup button. Look for an exit code of 0.

![image](https://github.com/drmason789/trixter-xdream-bike/assets/29954900/5a595ffe-9197-4d57-8ef3-a92c42fd39cb)

Copy the trixter zip file and the database backup file to a USB flash drive.
