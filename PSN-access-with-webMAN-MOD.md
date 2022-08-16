webMAN MOD blocks the login access to PSN while the CFW syscalls are enabled.

![image](https://user-images.githubusercontent.com/974897/179066632-d2b75d21-be4f-42c7-96ec-be68b4e8ce7f.png)


This is a safety protection implemented in conjunction with DeViL303 and Evilnat to prevent that the PSN user account or the system or both are banned from PSN because the system can be flagged if it's detected running CFW or HEN. Disabling the CFW syscalls reduce the chances of being flagged.

DISCLAIMER: Online access with modified PS3 systems violates the terms of SEN/PSN service. The author of webMAN MOD discourages the access to PSN online services for cheating, get advantage or any other activity that infringe the terms implied by the EULA of the service provider.

## Fixing Error 80710A06

The SSL Connect Handshake error may occur when the SSL certificate is not supported or cannot be verified.
In some cases it can be fixed updating the clock in Settings > Date and Time Settings > Date and Time > Set via internet.

## Risky Online Games

Popular games like Grand Theft Auto series, Call of Duty series, Destiny and other online games are some of the known titles that perform security checks against CFW syscalls.

Additional checks may be performed in these and other games. It is uncertain what other checks are done.

## How to access PSN

1. Mount the game using webMAN MOD menu or web commands
2. Press R2 + △ to disable CFW syscalls (or disable using Evinat's CFW Tools menu)
3. Log into PSN
4. Launch the game

## How to mount another game

Method #1
1. Mount the game, disable CFW syscalls, log into PSN, Launch the game
2. Restart the system to restore CFW syscalls
3. Mount the game like step 1

Method #2
1. Mount the game, disable CFW syscalls, log into PSN, Launch the game
2. Return to XMB
3. Enable CFW syscalls using Create Syscalls option in Evilnat's CFW Tools menu
4. Mount the game like step 1

Method #3
1. Enable PS3MAPI in PAD shortcut section of /setup.ps3 and save settings (this is needed only once)
2. Mount the game, disable CFW syscalls, log into PSN, Launch the game
3. Return to XMB
4. Mount the game like step 2

## Tips for safer PSN access

1. Turn off Settings > System Settings > Automatic Update
2. Uncheck the option Sign-in Automatically (Auto Sign-In) on **all** user accounts
3. Create a new PS3 user account and use only this account for online access.<br>
If your system is banned, you won't lose your purchased content.
4. Make this new user the default PS3 user when the system login
5. Logoff / Disconnect from PSN before create CFW Syscalls (or after return to XMB)
6. Do not run homebrews while connected to PSN (this is enforced by HEN / Cobra / Mamba)
7. Do not use cheats or game mods/menus while playing online. Keep a low profile.

## How to disable PSN access blocker

Delete `/dev_hdd0/tmp/wm_res/npsignin_plugin.rco` or rename it to prevent that webMAN MOD block the screen for Log In to PSN. Reboot.

If Mamba 8.4 or Cobra 8.3 is used, rename also the file `/dev_blind/vsh/resource/npsignin_plugin.lck`

## Accessing PSN from any FW version

1. Download ps3-updatelist.txt from [http://ps3.aldostools.org/ps3-updatelist.txt](http://ps3.aldostools.org/ps3-updatelist.txt)
2. Copy the file to /dev_hdd0/ps3-updatelist.txt
3. Log into PSN using your PSN account + Sony's generated device password

If you're already on latest CFW or HFW 4.89, the steps 1 & 2 are not needed.

## How to Login using Device Password
Go to [https://account.sonyentertainmentnetwork.com/login.action](https://account.sonyentertainmentnetwork.com/login.action)<br>
<br>
Enter login & password, then and follow these steps:<br>

![image](https://user-images.githubusercontent.com/974897/179063896-3bc5f56d-c946-4b56-b003-64e51981dc6e.png)
<br>

![image](https://user-images.githubusercontent.com/974897/179063930-7e4a3bdb-cb82-45a2-beeb-90c7a2977b0f.png)
<p>

![image](https://user-images.githubusercontent.com/974897/179064004-0a55170e-9723-48d0-832a-db4533b6c18e.png)
<p>
Disable CFW syscalls using R2+△, go to PlayStation Network > Sign In.<br>
Enter your user name and the password that appears in this screen (4).<br>
<br>
NOTE: If it fails try creating a new user and enter to PlayStation Network > Sign Up > Use an Existing Account.<br>

![image](https://user-images.githubusercontent.com/974897/179064057-6faa9401-4b3f-42ec-8f63-96968e7b1f3e.png)
<p>
Enter your login name and the generated password (step 4):<br>

![image](https://user-images.githubusercontent.com/974897/179064090-48468ffd-802f-4523-b976-652ac5d4150f.png)
<br>
It works for CFW and HEN.<br>
<p>
** Remember to uncheck auto sign in when using the XMB sign in form.<br>

![image](https://user-images.githubusercontent.com/974897/179064116-33308766-5ae1-47b0-b13c-71ed306776af.png)
