# webMAN MOD Setup

Access `0/setup.ps3` from the PS3 Internet browser to configure the plugin settings.

From a remote PC, smarphone or tablet access `http://ps3-ip-address/setup.ps3`

This page can be accessed from XMB > Game > webMAN MOD Setup > PS3 webMAN [Setup] or from sLaunchMOD / VSH menu.

![/setup.ps3](https://github.com/user-attachments/assets/a0f6b6d8-f2de-4a5e-962f-eff97d886f5b)


## Scan for Content

Expand the section `Scan for Content` to configure the USB ports and the content type allowed to be scanned.
![Scan for Content](https://github.com/aldostools/webMAN-MOD/assets/974897/191087aa-9998-4b0d-8430-efd8c41a6d7c)

* /dev_hdd0/game scans PSN games stored in /dev_hdd0/game and list them is the folder PLAYSTATION®3
* /dev_usb000 to /dev_usb007 scan for content in the selected USB devices formatted in FAT32. /dev_usb006 and /dev_usb007 are dynamic paths.
* /dev_ntfs scans PS3, PS1, DVD and BD ISOs in NTFS drives (full/standard editions only). Uncheck and use prepISO for better results.

```
* PLAYSTATION®3 scan games in /GAMES, /GAMEZ and /PS3ISO.
* PLAYSTATION®2 scan games in /PS2ISO in ISO or encrypted ISO (BIN.ENC) format. The external games are copied to internal HDD when mounted.
* PLAYSTATION® scan CUE/BIN, CCD/IMG or ISO games in /PSXISO and /PSXGAMES
* PLAYSTATION®PORTABLE scan ISO games in /PSPISO and /PSXGAMES (CSO/ZSO are not supported)
* Blu-Ray™ scan data ISO or BD ISO images in /BDISO 
* DVD Video scan DVD ISO images in /DVDISO. They are listed in Blu-ray™ and DVD menu.
* ROMS scan the retro games in /ROMS [sub-directories](https://github.com/aldostools/webMAN-MOD/wiki/ROMS-Support).
```
Next to each content type, there are additional options:
* /app_home = Add `★ app_home/PS3_GAME` or `★ PlayStation®3` on HEN. The option when enabled also mounts PS3 ISO on app_home.
* GAMEI = Scan GAMEI folder. This option allows to mount extracted PSN packages from USB devices and ps3netsrv
* Show PS2 Classic Launcher = lists the PS2 Classic Launcher in the PS2 sub-folder for easier access
* Auto CONFIG = this option copies the PS2 CONFIG to PS2ISO (if the CONFIG is found and PS2 ISO doesn't have one)
* ps1_netemu = Mount PS1 games using ps1_netemu, instead of the default emulator ps1_emu
* ps1_bios.bin = Use the external /dev_hdd0/tmp/wm_res/ps1_bios.bin instead of the default /dev_flash/ps1emu/ps1_rom.bin
* Show PSP Launcher = lists the PSP Launcher in the PSP sub-folder for easier access
* Show Video sub-folder = lists the RetroXMB videos in Bluray & DVD folder
* wm_ignore.txt = configure the file names to ignore during the scanning for content

Activate up to 5 remote servers and configure the IP address and port (default 38008). For more information on ps3netsrv visit [PS3 NET Server](https://github.com/aldostools/webMAN-MOD/wiki/~-PS3-NET-Server) section

## Dynamic Fan Control
![Dynamic Fan Control](https://github.com/user-attachments/assets/c8b1c09a-2774-43ff-8a49-ec89c432a7e8)

Configure fan controller mode, target temperature, fan speed range (%), manual fan speed, PS2 fan speed.

Manual fan speed uses a fan speed (%) for XMB and an increment (%) for in-game. The manual fan speed is used to reset the fan when the system returns to XMB.

For more information visit: [Fan Settings](https://github.com/aldostools/webMAN-MOD/wiki/~-Fan-Settings)

[ This section is shown expanded by default ]

## webMAN MOD Setup
![webMAN MOD Setup](https://github.com/user-attachments/assets/52e9301d-7f21-4fb8-8855-faeaf6e813cf)

Expand `webMAN MOD Setup` section to configure various settings related to startup, notification sounds, startup notification, apply noBD patch, disable background services, FTP password, restrict remote access to certain IP address, etc.

* Disable FTP Service prevents the start of FTP server when the plugin loads. The default port 21 and inactivity timeout can be changed.
* Disable NET Service prevents the start of the internal PS3NETSRV in port 38008
* Disable remote access to FTP/WWW services prevents the access from remote addresses except the IP specified. Pwd specifies the FTP/Admin password.

* Check `Auto Fix Clock` to update the PS3 system date/time automatically from [aldostools.org](http://ps3.aldostools.org/date.php) if the year < 2025.
* Check `QR` to display current URL as QR code.

## webMAN Games menu
![webMAN Games menu](https://github.com/user-attachments/assets/3b30d6a5-e891-4cbd-b2ca-123ea7fbfc42)

This section configures the webMAN Games menu on XMB, the covers, game title, auto-play options, cheats using Artemis engine, etc.

⚠️IMPORTANT: It's highly recommended to check `Disable content scan on startup` after installation.

* Covers: MM COVERS = Use local covers, ICON0.PNG = show PS3 default icon, DISC ICONS = show disc icons, ONLINE COVERS = show local+online covers<br>
* Languages: XMB and web GUI language. Choose among 23 languages. Some modules are English only.
* PARAM.SFO: Check to display game title from PARAM.SFO. Uncheck to display file name.<br>
* Info: Select additional to information show on game lists: `Path` + `ID` + `Version` + `Tags` (ISO/PS3/PS2/PS1/HDD/NTFS/etc)<br>
* Mount Info: 1=Show initial popup when game is mounted, 2=Show a popup when a game is mounted and on web commands<br>
* XMB Media: Music=Play music when plugin start, Video=Play video when plugin start<br>
* sMAN GUI: Check for sMAN GUI (blue+gray). Uncheck for original webMAN GUI (black+white)<br>
* ProDG: check this option to prevent conflict between ProDG and webMAN MOD remapping of /app_home/PS3_GAME
* Artemis: Enable internal Artemis cheats engine<br>
<br>
[ This section is shown expanded by default ]

## IDPS & MEM Setup
![IDPS & MEM Setup](https://github.com/aldostools/webMAN-MOD/assets/974897/e508ef56-4d61-46f6-a961-5c204a08f4d7)

This section configures spoofing of IDPS & PSID, disable CFW syscalls at system startup, selects the extended content profile, memory usage during content scanning and folder listing, BD & DVD regions, video recording settings.

Profile: selects the current extended content profile 1-4. This extends the scanning to GAMES_1, PS3ISO_1, PSXISO_1, ROMS_1, etc. for profile 1.<br>
Use combo `SELECT`+`L3` (+`R2`=profile1, +`L2`=profile2, +`R1`=profile3, +`L1`=profile4) to scan the additional content. Reload XMB to see the changes.

There are links to reset `/dev_htmp/tmp/wm_config.bin` to the default values, clear `wmtmp` folder, delete history, rebuild system, access recovery menu (NOR only) or toggle noBD mode.

More information about [webMAN memory usage](https://github.com/aldostools/webMAN-MOD/wiki/~-Plugin-Memory-Usage)

Home lets define the path of a default application to mount in app_home when a game is unmounted.<br>
Home path can be used also to define the default search in path used by the web command `/<folder-name>`<br>

`R2`+`START` will open the application, the web command or the URL defined in the Home path

## Overclocking Settings

![Overclocking](https://github.com/user-attachments/assets/714b602e-0c7d-4535-8352-28fd2cac50ab)

The default GPU Core and VRAM Clock speed settings used when the plugin starts is available since 1.47.48f 

Use the XMB settings to set a default GPU Core and VRAM Clock speed when the plugin starts or when the system returns to XMB.
Use the in-game settings to set a default GPU Core and VRAM Clock speed when a game starts.

Set the value to `Default` to keep the clock frequencies unchanged. The allowed values are between 300-1200 Mhz.

For per-game auto-overclocking add the tag `[RSX<Mhz>-<Mhz>]` to the file name or folder name of the game and leave in-game settings in 'Default'.

When a game is unmounted, the GPU Core and VRAM Clock speeds are restored to the default values for XMB (if configured).

Overclocking can be set using `/gpuclock.ps3?<mhz>|<mhz>` in `autoexec.bat`, `onxmb.bat`, `ingame.bat` or `/dev_hdd0/tmp/wm_ingame/<TITLE_ID>.bat`

Press `L2` or `R2` to skip the auto-overclicking when the system starts.

[ This section is shown expanded by default ]

> [!IMPORTANT]
> Overclocking reduces the life of the PS3, use with caution.

> [!WARNING]
> If the system freezes or the screen shows garabe, reboot the PS3 inmediately and enter into Recovery menu (CFW) or put an empty boot_plugin.txt (HEN) to disable webMAN MOD. Delete `/dev_hdd0/tmp/wm_config.bin` through a File Manager and re-install webMAN MOD.

## XMB/In-Game PAD Shortcuts
![XMB/In-Game PAD Shortcuts](https://github.com/aldostools/webMAN-MOD/assets/974897/3ef660c6-c4d2-4848-83ed-ea96eea38101)

This section lets disable specific PAD shortcuts that could cause conflicts with other applications.

* PS3 DISC = Disable syscalls when a physical PS3 game disc is mounted 
* CCAPI = Option to disable old CCAPI syscalls 200, 201, 202, 203, 204 (obsolete)
* PS3MAPI = Enable or disable PS3MAPI server. Restore CFW syscalls requires PS3MAPI enabled.

Custom combo `R2`+`SQUARE` lets configure custom actions using [webMAN Commands](https://github.com/aldostools/webMAN-MOD/wiki/Web-Commands)

<details>
<summary>Predefined examples for <b>R2</b>+<b>SQUARE</b></summary><pre>
/xmb.ps3$block_servers - Block access to PSN servers in LV2 memory
/xmb.ps3$disable_syscalls?keep_ccapi - Disable CFW syscalls keeping syscalls 200, 201, 202, 203, 204
/xmb.ps3$screenshot - Take screenshot of XMB
/xmb.ps3$video - Play xmb video
/xmb.ps3$music - Play xmb music
/cpursx.ps3?mode - Toggle fan mode: manual / dynamic
/klic.ps3?log - Toggle auto log of klicensees
/refresh.ps3?xmb - Scan games (refresh XML) and reload XMB (requires app_home icon)
/play.ps3?remoteplay - Start PS3 Remote Play for PSP/Vita
/install_ps3/dev_hdd0/packages - Install packages in /dev_hdd0/packages (keep files)
/beep.ps3;/move.ps3/dev_hdd0/vsh/task/*.pkg&to=/dev_hdd0/packages - Move downloaded pkg files stuck at 99% to Package Manager
</pre>
</details>

## Startup Delays
![Startup Delays](https://github.com/aldostools/webMAN-MOD/assets/974897/857968a8-16d0-421d-8995-eaa05b3e0558)

This section is used to extend the wait time for USB devices when the plugin is started.
