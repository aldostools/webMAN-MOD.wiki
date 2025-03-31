# webMAN MOD ![Current](https://img.shields.io/github/v/release/aldostools/webMAN-MOD?label=Current%20Release)

webMAN MOD is a homebrew plugin for PlayStation®3 forked from the original webMAN/sMAN by DeanK with many features added.

The application provides extended services for PS3 console like web server, ftp server, file manager, netiso, ntfs, gamepad emulation, ps3mapi, tasks automation, memory debugger and more.

<img src="https://raw.githubusercontent.com/aldostools/webMAN-MOD/master/README.png" width="800">

Our goal is to create an AIO plugin that includes many of the features available on the PS3 Scene in an easy and intuitive way. webMAN MOD is the result of the hard work of several users, developers and artists that collaborated with development, knowledge, resources, feedback & ideas.

# What is webMAN MOD?
webMAN MOD is a homebrew plugin for designed for jailbroken PS3 consoles running custom firmware (CFW) or HEN (Homebrew Enabler) that offers a wide range of tools to manage and play games, as well as control system features. Think of it as an all-in-one solution that integrates seamlessly with the PS3’s XMB (XrossMediaBar) menu, making it a popular choice among enthusiasts in the PS3 homebrew scene.

At its core, webMAN MOD acts as a background service, allowing you to mount and launch game backups (in ISO or folder format) directly from the XMB without needing to open a separate app. It supports a variety of game types, including PS3, PS2, PS1, and PSP titles, and can handle content stored on the internal hard drive, external USB drives, or even networked devices via a server called ps3netsrv. Beyond games, it provides features like a built-in web server, FTP server, file manager, and dynamic fan control to keep your console cool during use. It also includes extras like screenshot and video recording capabilities, gamepad emulation, and support for cheats through the Artemis patch engine.

What sets webMAN MOD apart from the original webMAN is the extensive work by developer Aldo Vargas (aldostools) and contributions from others in the community. They’ve added a ton of features over the years—stuff like improved file copying, support for NTFS and exFAT drives, and a more polished interface with options for custom themes and cover art display. It’s highly customizable too; you can tweak settings through a web browser by accessing your PS3’s IP address or use button combos on the XMB to trigger actions like refreshing game lists or rebooting the system.

Compared to other PS3 backup managers like multiMAN or IRISMAN, webMAN MOD stands out for its speed and convenience. It runs in the background, so you don’t have to leave the XMB to load games, and it’s lightweight enough to coexist with other tools. That said, it’s more geared toward mounting and launching games rather than offering the detailed file management or disc-ripping options you’d get with multiMAN. It’s also unique in its ability to stream games over a local network, a feature that’s pretty rare in the PS3 scene.

The plugin has been around for over a decade, evolving with input from a dedicated community. It supports all PS3 models— Fats, Slims, and Super Slims— as long as they’re on compatible firmware, typically 4.46 to 4.92 with Cobra or Mamba payloads enabled. For non-CFW users, it works with PS3HEN on hybrid firmware (HFW) versions like 4.84 to 4.88. Installation is straightforward: you drop a .PKG file onto your PS3, install it, and it’s ready to go, often pre-configured with sensible defaults.

In short, webMAN MOD is a powerful, versatile tool that turns a jailbroken PS3 into a more flexible gaming machine. It’s not just about playing backups— it’s about giving you control over your console in a way Sony never intended, all while keeping things fast and user-friendly.

# Background History

Following the PS3 jailbreak in 2010, an [open source backup manager](https://github.com/moh-sakhaii/Moh-s-Open-manager) was released to the community allowing to copy and mount PS3 games directly on the jailbroken console. Several forks were released to the public; most of them with minimal changes. Among them [multiMAN](https://github.com/twinaphex/multiman-slim) and [Iris Manager](https://github.com/Estwald/irismanager-4-x) stood out among the rest due their new features, graphical interface, integrated ftp server and file manager.

Many companies found this was a new niche and tried to monetize this emerging market. Cobra Team developed an infamous USB dongle for FW 3.55 (and later ODE) that added outstanding features like ISO support, backups from recordable media discs, play from network storage, etc. To complete their product they contacted [DeanK](https://ps3.brewology.com/store/adminso/edit.php?id=24) to develop a custom version of multiMAN that would take advantage of their payload. In 2012, multiMAN Cobra Manager (aka mmCM) was released along with [multiMAN 4.x](https://store.brewology.com/ahomebrew.php?brewid=24). In this process, DeanK gained a lot of experience with [Cobra API](https://github.com/aldostools/webMAN-MOD/blob/master/cobra/cobra.h); although the payload itself for the time was a secret.

In 2012 the [lv0ldr keys](https://wololo.net/2012/10/24/ps3-blown-open-scene-chaos-lv0-keys-leaked-and-working/) were leaked by the hacking group "The Three Musketeers", leading the access to [4.x keys](https://wololo.net/2012/11/11/ps3-4-31-isoldr-lv2ldr-keys-released-install-cfw-on-almost-any-ps3/). Soon [flat_z](https://twitter.com/flat_z/status/294371165760274432) with other developers disclosed how to create custom [PSP minis](https://wololo.net/2013/04/09/psp-games-and-homebrews-running-on-the-ps3-through-a-hack/) and [PS2 Classics](https://www.psx-place.com/threads/old-repost-ps2-classics-algorithm-published-by-flatz.37344/) for CFW. Cobra-USB/ODE lost most of their competitive advantages and retired from the market. Months later STLcardsWS -from [PSX-PLACE](https://www.psx-place.com/threads/about-cobra-v7-xx-cfw-the-dongle-less-cobrausb.2389/)- contacted the Cobra Team for an interview and asked them why not release the source code now that the product was not longer profitable. Cobra Team accepted and released a raw version of [Cobra-USB 6.0](https://github.com/Joonie86/CobraUSB/tree/master/USB). After the first source code release, U$er then was able to create a plugin system out of the source. Weeks later, the lead programmer released in November 2013 a cleaned version of the [source code of Cobra 7.0](https://github.com/Joonie86/Cobra-7.00) along with the first <a title="based on CFW 4.46 Rogero">4.46 CFW Cobra</a> *dongle-less* and as bonus included new features like a boot plugins and NTFS ISO support making use of the [NTFS library](https://github.com/Estwald/libntfs_ext) developed by [Estwald](https://github.com/Estwald) -author of Iris Manager.

With many variations of <a title="4.46 Rogero, Habib, Ferrox, MLT, Rebug">CFW 4.46 with Cobra support</a> available and a lot of information included in the source code released, a new revolution started in PS3 scene, starting with the development of custom plugins like webMAN. Rebug Team released subsequents versions of [Cobra payload](https://github.com/Joonie86/Cobra-7.3) merging the improvements from several developers like Habib, NzV, KW, DeanK and <a title="aldostools, Joonie, Haxxxen, Evilnat, Alexander, TheRouletteBoi, Bguerville, rancid-0, OsirisX">many others</a>. Now it's maintained by [Evilnat](https://github.com/Evilnat/Cobra-PS3).

DeanK with his vast experience in GUI & Cobra API, initially developed 2 plugins: [ftp server](https://deanbg.com/ftp_server.sprx) and a [web server](https://deanbg.com/web_server.sprx) that allowed mount games directly from XMB. The idea was clever & simple: generate an XMBML menu with links to the games and the local web server would receive the request to mount the selected game. Later to reduce memory usage, both plugins were merged into one open source plugin called "webftp_server" -or best known as [webMAN](https://github.com/aldostools/webMAN-MOD/blob/master/_Projects_/tools/original%20plugins/webMAN_1.47.zip). And more recently [sMAN](https://github.com/aldostools/webMAN-MOD/blob/master/_Projects_/tools/original%20plugins/sMAN_1.12.zip)

Other developers like [M@tsumot0](https://github.com/matsumot0) and [zar](https://github.com/zarh) developed a fork localized to [23 languages](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/updater/pkgfiles/USRDIR/lang) and including IDPS/PSID spoofing. It was named webMAN-MOD. [aldostools](https://github.com/aldostools) joined the team adding new features -some of them make use of the new features in Cobra payload- and merging the contributions from other developers until the software product that we have today.

# Quick installation Tutorial
* Download webMAN MOD Installer and the optional Add-Ons from [Github](https://github.com/aldostools/webMAN-MOD/releases) or [Brewology](https://store.brewology.com/ahomebrew.php?brewid=310)
  - **[webMAN MOD Installer](https://store.brewology.com/get/homebrew.php?id=310&fid=2351)** (required)
  - [prepISO](https://store.brewology.com/get/homebrew.php?id=310&fid=2188) (Optional) - Used to scan content in external HDD formatted in exFAT or NTFS
  - [PSP Remasters Launcher](https://store.brewology.com/get/homebrew.php?id=310&fid=2186) / [PSP Minis Launcher](https://store.brewology.com/get/homebrew.php?id=310&fid=2185) (Optional) - Used to launch PSP games in ISO format
  - [PS2 Classics Launcher](https://store.brewology.com/get/homebrew.php?id=310&fid=2187) (Optional) - Used to launch encrypted PS2 games on HEN/CFW
  - [PS2 CONFIG Database](https://github.com/aldostools/webMAN-MOD/releases/download/1.47.48/PS2CONFIG.pkg) (Optional) - Needed for auto-configure PS2 games on HEN only
  - [Covers Pack for PS3 games](https://github.com/aldostools/Resources/releases/download/1.0/EP0001-BLES80608_00-COVERS0000000000.pkg) (optional)
  - [Covers Pack for PSX/PS2 games](https://github.com/aldostools/Resources/releases/download/1.0/EP0001-BLES80608_00-COVERS00000RETRO.pkg) (optional)
* Copy the package files to the root of a pendrive or USB storage formatted in FAT32 MBR
* Install the packages from Package Manager > Install Packages > Standard
* Complete the installation running webMAN MOD Installer (find the icon under Games column on XMB)
  - Keep pressing `L1` until reboot to install full edition
  - Keep pressing ` ✖ ` until reboot to install lite edition
* After installation webMAN MOD Installer can be deleted (Optional)

### Additional configurations
* [Setup webMAN MOD Options](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options) - ⚠️Disable scan for content at startup then save.
  * [Fan Settings](https://github.com/aldostools/webMAN-MOD/wiki/~-Fan-Settings) (Optional)
  * [Setup PS3 NET Server](https://github.com/aldostools/webMAN-MOD/wiki/~-PS3-NET-Server) (Optional)
  * [Plugin Memory Usage](https://github.com/aldostools/webMAN-MOD/wiki/~-Plugin-Memory-Usage) (Optional)
* [Setup Game Paths & Covers](https://github.com/aldostools/webMAN-MOD/wiki/Game-Paths-&-Covers) - Use prepISO or `SELECT`+`L3` to refresh the game list.

### Additional Addons (Optional)
* [Apollo Save Tool PS3](https://store.brewology.com/get/homebrew.php?id=321&fid=2369) - Use for Save Data management & PS2 Classics creation
* [Artemis PS3](https://github.com/aldostools/Resources/releases/download/Addons/ArtemisPS3-GUI-wMM.pkg) - Use for select cheats for the built-in Artemis patch engine.
- [IRISMAN](https://store.brewology.com/ahomebrew.php?brewid=250) - Use for dump ISO, download covers, advanced file management
* [Movian](https://github.com/aldostools/Resources/releases/download/Addons/movianM7-deank-playstation3.pkg) - Use to play music & videos.
- [multiMAN](https://store.brewology.com/ahomebrew.php?brewid=24) - Use for dump ISO, download covers, advanced file management, PS2 Classics creation
* [RetroArch CE](https://github.com/aldostools/Resources/releases/download/RetroArch_CE/RetroArch_CE.pkg) - Used to play ROMS

### webMAN MOD Customization Addons (Optional)
* [webMAN MOD Themes](https://github.com/aldostools/Resources/releases/tag/Themes) - Change icons in webMAN Games menu
* [XMB Randomizers](https://github.com/aldostools/Resources/releases/tag/XMB_Randomizers) - Change XMB style (lines, themes, sounds, etc)

# Supported FW versions
- Support on all custom firmwares with [Cobra](https://github.com/Evilnat/Cobra-PS3/tree/master/8.4) feature enabled (ver 4.46-[4.92 CEX](https://www.brewology.com/?p=4831), DEX & DECR)
- Support on [Evilnat firmware](https://www.brewology.com/?p=4745) (ver 4.87.2-4.92 CEX, DEX, PEX, D-PEX)
- Support on [REBUG firmware](https://mega.nz/folder/BVkghApB#A1D4MvJinaOCLoqUfxsFGw) with Cobra feature disabled (ver 4.84.2-4.86.1 CEX, DEX & DECR) 
- Support on REBUG firmware with [Mamba](https://github.com/aldostools/mamba) loaded via boot_plugins_nocobra_kernel.txt (ver 4.86.1 CEX & 4.84.2 DEX) 
- Support on [PS3HEN](https://www.brewology.com/?p=4767) on 4.82-4.84 OFW CEX & DEX and 4.84-4.92 HFW
- Support on classic custom firmware with [Mamba](https://github.com/aldostools/mamba) loaded via [IRISMAN](https://github.com/aldostools/IRISMAN/releases) (ver 3.41-4.92 CEX, DEX & DECR)
- Support on classic custom firmware with Mamba/PRXLoader (ver 3.41-4.92 CEX, DEX & DECR)
- Support on classic custom firmware with PRXLoader (ver 3.41-4.92 CEX, DEX & DECR)

⚠️**IMPORTANT**: To support firmware 4.70 and lower, must recompile the project without LAST_FIRMWARE_ONLY in flags.h.

- All PS3 Models (including all fat, Slim 20xx, 21xx, 25xx, 3xxx & SuperSlims 4xxx) are supported via [PS3HEN payload](http://ps3xploit.me)
- All PS3 Models capable to downgrade to 3.56 or lower are supported via [BGToolset](http://ps3toolset.com) or PS3Xploit Flash Writer [[4.85](https://github.com/ps3xploit/flash-writer)] | [[4.90-4.91](https://aldostools.github.io/flashwriter)]<br>
  These include all fat, Slim 20xx, 21xx and certain 25xx models (which require [Minimum Version Checker](https://www.psx-place.com/resources/minverchk-minimum-version-checker.610/) or [BGToolset](http://ps3toolset.com) to confirm).<br>
  See *[http://www.psdevwiki.com/ps3/SKU_Models](http://www.psdevwiki.com/ps3/SKU_Models)* for CFW compatibility.

# How to build

Requirements for Windows:
- git, clone this repository with the following command: *git clone https://github.com/aldostools/webMAN-MOD.git*
- Official PS3 SDK v3.40 or 4.00 complete leaked version (or later), google is your friend to find it
- GCC (for Windows [MinGW](http://sourceforge.net/projects/mingw) with mingw32-base will be fine) or [Cygwin (x86/x64)](https://cygwin.com/install.html)
- [Open Source PSL1GHT SDK](https://github.com/Estwald/PSDK3v2) to compile [prepISO](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/prepISO), [PKG/ROM Launcher](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/pkglaunch) and the [PKG Installer](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/updater/source)

Requirements for GNU/Linux:
- An x86 linux distribution, Fedora 20 is tested working
- git, clone this repository with the following command: *git clone https://github.com/aldostools/webMAN-MOD.git*
- Official PS3 SDK v400.001 leaked version (or later)
- Official Cell OS Lv-2 leaked toolchain (a 4.1M patched GCC 4.1.1 version)
- wine for the missing linux tools
- A compiled [Scetool](https://github.com/aldostools/webMAN-MOD/blob/master/scetool.exe) binary, [ps3 keys](https://github.com/aldostools/webMAN-MOD/tree/master/data)
- [Open Source PSL1GHT SDK](https://github.com/Estwald/PSDK3v2) to compile [prepISO](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/prepISO), [PKG/ROM Launcher](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/wm_url_launcher) and [PKG Installer](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/updater/source)

***

[@rhynec](https://github.com/rhynec?tab=repositories) has prepared two github repos which provide pre-compiled PSL1GHT toolchains:
- [SDK-Mirror](https://github.com/PS3SDK-Misc/SDK-Mirror): Mirrored and re-packaged pre-compiled toolchains from various authors.
- [SDK-Build](https://github.com/PS3SDK-Misc/SDK-Build): Automated builds of the PSL1GHT toolchain, with the psdk variant meant as a re-creation of PSDK3v2 for Linux (using gcc 4), and the ps3dev-latest variant being a working build of latest ps3dev sources (using an older commit to PSL1GHT, since newer commits seems to break builds).

[@bucanero](https://github.com/bucanero/ps3toolchain) also has prepared a [ps3l1ght SDK toolchain repo](https://github.com/bucanero/ps3toolchain) for Linux and Mac.

# Troubleshooting

The first thing that you always should try when a bug is found in webMAN MOD is **update to the latest build** using the online updater in `webMAN Games` > `webMAN Setup` > `Update webMAN MOD` > `Install`

If that doesn't fix the issue, then go to the [webMAN MOD releases](https://github.com/aldostools/webMAN-MOD/releases)
Download one or 2 previous versions (e.g. .44, .43, .42, etc.) just in case the latest build has some issues. It is recommended to uninstall the current version before installing a previous build.

💡 NOTE: The latest builds are constantly updated every time a new commit is published. It's recommended to update only if you need a new feature or have issues with your current build.

If the issue is still present in the previous builds, the issue could be caused by other elements:<br>
1- It could be a bad configuration or corrupted. Try deleting `/dev_hdd0/tmp/wm_config.bin` and configure it again in [`/setup.ps3`](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options)<br>
2- Other plugins or mods could be preventing the proper operation of webMAN MOD<br>
<u>Remove any other plugins</u> from `/dev_hdd0/boot_plugins.txt` and test again without them loaded.<br>
3- Mods to the system files done by users, homebrew stores or homebrews often cause issues (a fresh FW update is usually suggested)<br>
4- Some issues could be related with external devices (disk, USB enclosure, cable, network, power, etc) or internal failures. Test moving the games to the internal disk or try replacing the external devices.<br>
5- Ask for help in [PSX-PLACE forums](https://www.psx-place.com/forums) or open an issue reporting the bug. Include details about your current settings, game path and operating environment (HEN / CFW, CEX / DEX, FW version, PS3 model).

If the system is freezing after some event, it's recommended to enable Cobra/HEN debug mode to capture the system log messages using [socat](http://www.dest-unreach.org/socat/).
```
socat -u udp-recv:18194 stdout
```

# Donations

💡 If you like webMAN MOD, then feel free to contribute with a *small donation*, I'd really appreciate it!<br>
   Donate @ [paypal.me/aldostools](https://www.paypal.me/aldostools) or buy me a coffee @ [ko-fi.com/aldostools](https://ko-fi.com/aldostools)
