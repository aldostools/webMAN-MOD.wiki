# webMAN MOD Setup

Access `0/setup.ps3` from the PS3 Internet browser to configure the plugin settings.

From a remote PC, smarphone or tablet access `http://ps3-ip-address/setup.ps3`

This page can be accessed from XMB > Game > webMAN MOD Setup > PS3 webMAN [Setup] or from sLaunchMOD / VSH menu.

![/setup.ps3](https://github.com/aldostools/webMAN-MOD/assets/974897/2915cf0e-c3cb-4f1c-9d72-c65af576e1bd)

## Scan for Content

Expand the section `Scan for Content` to configure the USB ports and the content type allowed to be scanned.
![Scan for Content](https://github.com/aldostools/webMAN-MOD/assets/974897/0caf179b-81e1-42d8-9c48-2646a635576d)

Next to each content type, there are additional options:
* /app_home = Add `★ app_home/PS3_GAME` or `★ PlayStation®3` on HEN. The option when enabled also mounts PS3 ISO on app_home.
* GAMEI = Scan GAMEI folder. This option allows to mount extracted PSN packages from USB devices and ps3netsrv
* Show PS2 Classic Launcher = lists the PS2 Classic Launcher in the PS2 sub-folder for easier access
* Auto CONFIG = this option copies the PS2 CONFIG to PS2ISO (if the CONFIG is found and PS2 ISO doesn't have one)
* ps1_netemu = Mount PS1 games using ps1_netemu, instead of the default emulator ps1_emu
* ps1_bios.bin = Use the external /dev_hdd0/tmp/wm_res/ps1_bios.bin instead of the default /dev_flash/ps1emu/ps1_rom.bin
* Show PSP Launcher = lists the PSP Launcher in the PSP sub-folder for easier access
* Show Video sub-folder = lists the RetroXMB videos in Bluray & DVD folder
* wm_ignore.txt = configure the file names to ignore

Active up to 5 remote servers and configure the IP address and port (default 38008).

## Dynamic Fan Control
![1](https://github.com/aldostools/webMAN-MOD/assets/974897/31331f58-485f-4447-b910-ae64ca33c910)

Configure fan controller mode, target temperature, fan speed range (%), manual fan speed, PS2 fan speed.

More info: [Fan Settings](https://github.com/aldostools/webMAN-MOD/wiki/~-Fan-Settings)

[ This section is shown expanded by default ]

## webMAN MOD Setup
![5](https://github.com/aldostools/webMAN-MOD/assets/974897/da6ea1b5-d8fb-4ca7-ab7e-8fb0103b4177)

Expand `webMAN MOD Setup` section to configure various settings related to startup, sound, startup notification, apply noBD patch, disable background services, FTP password, restrict remote access to certain IP address, etc.

## webMAN Games menu
![7](https://github.com/aldostools/webMAN-MOD/assets/974897/49002cfe-fc24-4e44-9fb7-f36f456446b5)

This section configures the webMAN Games menu on XMB, the covers, game title, auto-play options, cheats using Artemis engine, etc.

IMPORTANT: It's highly recommended to check `Disable content scan on startup` after installation.

[ This section is shown expanded by default ]

## IDPS & MEM Setup
![4](https://github.com/aldostools/webMAN-MOD/assets/974897/e508ef56-4d61-46f6-a961-5c204a08f4d7)

This section configures spoofing of IDPS & PSID, disable CFW syscalls at system startup, selects the extended content profile, memory usage during content scanning and folder listing, BD & DVD regions, video recording settings.

There are links to reset wmconfig.bin to the default values, clear `wmtmp` folder, delete history, rebuild system, access recovery menu, 

## XMB/In-Game PAD Shortcuts
![3](https://github.com/aldostools/webMAN-MOD/assets/974897/3ef660c6-c4d2-4848-83ed-ea96eea38101)

This section lets disable specific PAD shortcuts that could cause conflicts with other applications.

* PS3 DISC = Disable syscalls when a physical PS3 game disc is mounted 
* CCAPI = Option to disable old CCAPI syscalls 200, 201, 202, 203, 204 (obsolete)
* PS3MAPI = Enable or disable PS3MAPI server

Custom combo `R2`+`SQUARE` lets configure custom actions using [webMAN Commands](https://github.com/aldostools/webMAN-MOD/wiki/Web-Commands)

## Startup Delays
![2](https://github.com/aldostools/webMAN-MOD/assets/974897/857968a8-16d0-421d-8995-eaa05b3e0558)

This section is used to extend the wait time for USB devices when the plugin is started.
