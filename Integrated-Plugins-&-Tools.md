# Integrated Plugins
- [sLaunch plugin](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/slaunch) : GUI to navigate and mount the games from any place on the XMB
- [VSH Menu plugin](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/vsh_menu) : GUI to execute commands from any place on the XMB
- [wm_proxy plugin](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/wm_proxy) : Proxy that redirects XMB menu actions to web commands
- [RAWSECISO plugin](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/rawseciso) : Proxy that handles the SCSI requests by Cobra to access the ISO images stored in exFAT/NTFS devices
- [NETISO plugin](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/netiso) : Proxy that handles the SCSI requests by Cobra to access content stored in the remote servers ([ps3netsrv](https://github.com/aldostools/webMAN-MOD/wiki/~-PS3-NET-Server))
- [Video REC plugin](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/video_rec) : Standalone plugin that records video from games. When used, webMAN MOD is unloaded to free memory.
- [VshFpsCounter](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/VshFpsCounter) : FPS counter + system info OSD overlay by @[TheRouLetteBoi](https://github.com/TheRouletteBoi/RouLetteVshMenu/releases/tag/fps-counter-2.7)
- [ps3mon](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/ps3mon) - PS3 Monitoring project by @[kostirez1](https://github.com/kostirez1) (WIP)

# Addons Components

## Covers Packs
- [Covers Pack for PS3 games](https://github.com/aldostools/Resources/releases/download/1.0/EP0001-BLES80608_00-COVERS0000000000.pkg) - Over 10,300 covers for PS3 retail games, PKG & homebrews
- [Covers Pack for PSX/PS2 games](https://github.com/aldostools/Resources/releases/download/1.0/EP0001-BLES80608_00-COVERS00000RETRO.pkg) - Over 9800 covers for PSX and +10,300 covers for PS2 games
- [Covers Pack 3D for PSX/PS2 games](https://github.com/aldostools/Resources/releases/download/1.0/EP0001-BLES80608_00-COVERS000000003D.pkg) - includes 9,553 covers for PSX and PS2 in 3D perspective.
- [Covers Pack for PSP games](https://github.com/aldostools/Resources/releases/download/1.0/EP0001-BLES80608_00-COVERS0000000PSP.pkg) - includes 4,369 covers for PSP.

## Addons
- [prepISO](https://store.brewology.com/get/homebrew.php?id=310&fid=2188) : tool that scans content stored in exFAT/NTFS/ext2/3/4 devices and prepares the settings files needed by RAWSECISO plugin
- [ps3netsrv](https://github.com/aldostools/webMAN-MOD/wiki/~-PS3-NET-Server) : Remote content distribution server for [Windows/linux](https://github.com/aldostools/ps3netsrv/releases) and [other platforms](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/ps3netsrv/bins) that uses Cobra's NETISO protocol for streaming of content
- [PKG/ROM Launcher](https://store.brewology.com/get/homebrew.php?id=310&fid=2183) : Executes PS3 applications and ROMS via [RetroArch](https://store.brewology.com/ahomebrew.php?brewid=152). Requires that the debug icon "★ app_home/PS3_GAME" be present on XMB
- [PS2CONFIG](https://github.com/aldostools/webMAN-MOD/releases/download/1.47.48/PS2CONFIG.pkg) : Database of PS2 CONFIG files needed to improve the compatibility of certain PS2 games
- [WM Themes](https://github.com/aldostools/Resources/releases/tag/Themes) : Set of packages that customize the look of the XMB icons used by webMAN MOD
- [Web Apps](https://github.com/aldostools/Resources/releases/tag/WebApps) : Set of packages that customize the look of the XMB icons used by webMAN MOD
- [Reload XMB](https://store.brewology.com/get/homebrew.php?id=310&fid=2184) : PS3 application that forces the reload of XMB icons
- [Boot MAMBA](https://github.com/aldostools/Resources/releases/tag/Addons) : Package that installs MAMBA payload for use on Rebug 4.84/4.85/4.86 or Evilnat CFW 4.87-4.93 with Cobra disabled
- `install_ps3-updatelist.txt.pkg` - Installs /dev_hdd0/ps3-updatelist.txt to block PUP updates and let access to PSN on previous firmware versions.
- `install_full_boot_plugins.txt.pkg` - Installs /dev_hdd0/boot_plugins.txt to load webMAN MOD Full Edition at startup.
- `install_lite_boot_plugins.txt.pkg` - Installs /dev_hdd0/boot_plugins.txt to load webMAN MOD Lite Edition at startup.
- [Install RAP licenses](https://github.com/aldostools/Resources/releases/download/Addons/install_ps2_psp_launchers_licenses.pkg) - Install PS2 & PSP Launchers licenses in /dev_hdd0/exdata
- [License_Pack_Bin.pkg](https://raw.githubusercontent.com/aldostools/Resources/refs/heads/main/License_Pack_Bin.pkg) - Installs rap.bin in /dev_hdd0/exdata

## Launchers
- [PS2 Classics Launcher](https://store.brewology.com/get/homebrew.php?id=310&fid=2187) : PS3 application required to launch PS2 Classics games in .BIN.ENC format
- [PSP Remasters Launcher](https://store.brewology.com/get/homebrew.php?id=310&fid=2186) : PS3 application required to launch PSP Remaster games in ISO format
- [PSP Minis Launcher](https://store.brewology.com/get/homebrew.php?id=310&fid=2185) : PS3 application required to launch PSP Mini games in ISO format

## AIO Backup Managers
- [RetroArch](https://store.brewology.com/ahomebrew.php?brewid=152) : Required to launch the emulators that run the classic games in ROM format
- [MOVIAN](https://store.brewology.com/ahomebrew.php?brewid=196) : Required to play audio and videos in non-nantive formats like MKV
- [multiMAN](https://store.brewology.com/ahomebrew.php?brewid=24) : Optional. Use for dump ISO, download covers, advanced file management
- [IRISMAN](https://store.brewology.com/ahomebrew.php?brewid=250) : Optional. Use for dump ISO, download covers, advanced file management
- [Artemis](https://store.brewology.com/ahomebrew.php?brewid=291) : Optional. Use for select cheats for the built-in Artemis patch engine.
- [Apollo Save Tool](https://store.brewology.com/get/homebrew.php?id=321&fid=2369) : Optional. Use for Save Data management & PS2 Classics creation

# Tools 

- [webMAN Installer](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/updater) - Custom installer for webMAN MOD components
- [pkg_custom.exe](https://github.com/aldostools/webMAN-MOD/raw/master/_Projects_/updater/pkg_custom.exe) / [SRC](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/pkglaunch/pypkg) - Python PKG installer tool by CaptainCPS-X and lmn7
- [Original plugins](https://github.com/aldostools/webMAN-MOD/blob/master/_Projects_/tools/original%20plugins) - Original webMAN and sMAN source code by DeanK
- [Cobra GenPs3Iso, ps3gen & more tools](https://github.com/aldostools/webMAN-MOD/blob/master/_Projects_/tools) - Additional PC tools for use with webMAN MOD
- [scetool](https://github.com/aldostools/webMAN-MOD/blob/master/scetool.exe) - scetool 0.3.1 by naehrwert for self encryption
- [keys](https://github.com/aldostools/webMAN-MOD/tree/master/data) - PS3 keys used by scetool
- [PARAM.SFO Editor](https://github.com/aldostools/webMAN-MOD/blob/master/_Projects_/updater/PARAM_SFO_Editor.exe) - SFO editor by aldostools
- [wm_custom.xml](https://github.com/aldostools/webMAN-MOD/blob/master/_Projects_/updater/pkgfiles/USRDIR/xmb/wm_custom.xml) - Customize & copy it to /dev_hdd0/wm_custom.xml
- [ps3-updatelist.txt](https://ps3.aldostools.org/ps3-updatelist.txt) - Copy it to /dev_hdd0/ps3-updatelist.txt to bypass PS3 update / [PSN Login Tutorial](https://www.psx-place.com/threads/psn-access-using-cfw-4-88.37268/#post-332979)

# Online Tools

- Home : [http://ps3.aldostools.org](http://ps3.aldostools.org) - Useful links for PS3 and webMAN MOD
- webPAD : [http://pad.aldostools.org](http://pad.aldostools.org) - Online virtual game pad. Or use `<ps3-ip-address>/pad.html`.
- Resources : [https://github.com/aldostools/resources](https://github.com/aldostools/resources) - Online resources for webMAN MOD

## Online Databases

- [IRD database](https://ps3.aldostools.org/ird.html) - Jonnysp's collection of IRD files
- [PS2 CONFIG database](https://ps3.aldostools.org/ps2config.html) - Collection of PS2 CONFIG files for ISO and PS2 Classics
- [PS3 Update database](https://ps3.aldostools.org/updates.html) - Collection of official PS3 updates for direct download
- [PS3 Codelist database](https://ps3.aldostools.org/codelist.html) - Collection of PS3 [cheat codes](https://github.com/bucanero/ArtemisPS3/tree/master/docs/codes) for Artemis patch engine 
- [LSD/SBI database for PSX](https://ps3.aldostools.org/lsd.html) - Collection of LibCrypt Subchannel Data for PSX games
- [DKEY database](https://ps3.aldostools.org/dkey.html) - Redump's Decryption Keys for PS3 Disc Images (.key/.dkey)


## Libraries

- [libcobra](https://github.com/aldostools/webMAN-MOD/blob/master/cobra/cobra.c) - Custom version of the official [Cobra library](https://github.com/Joonie86/Cobra-7.00/tree/master/446/EXTRA) which is also used.
- [libntfs for SPRX](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/libs/libntfs-master) - Port of the [NTFS library for PS3](https://github.com/Estwald/libntfs_ext) by @freddy38510, @bguerville, @Zarh, deank, @Joonie86 for use on PS3 SPRX.
- [libntfs_ext](https://github.com/Estwald/libntfs_ext) - NTFS / ext2/3/4 library ported to PS3 L1GHT by @Estwald for use on [prepISO](https://github.com/aldostools/webMAN-MOD/blob/master/_Projects_/prepISO).
- [libfatfs](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/libs/libfatfs-master) - exFAT file system library ported by @lmirel for use on [prepISO](https://github.com/aldostools/webMAN-MOD/blob/master/_Projects_/prepISO)
- [libzip](https://github.com/aldostools/webMAN-MOD/blob/master/_Projects_/wm_url_launcher/lib/libfatfs.a) - .ZIP archive handlie and extraction modified by @bucanero
- [libunrar](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/libs/libunrar-ps3-master) - .RAR archive handling and extraction ported for PS3 by @bucanero
- [libun7zip](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/libs/libun7zip-master) - .RAR archive handling and extraction ported for PS3 by @bucanero
- [libtinytar](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/libs/libtinytar-master) - .TAR archive handling and extraction ported for PS3 by @bucanero
- [libmd5](https://github.com/aldostools/webMAN-MOD/blob/master/lib/libmd5.a) - Library for MD5 hash calculation of files.
- [VSH stub libraries](https://github.com/aldostools/webMAN-MOD/tree/master/lib) - Archive libraries required for [VSH exports](https://github.com/aldostools/webMAN-MOD/tree/master/vsh).

