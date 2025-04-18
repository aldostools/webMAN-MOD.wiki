# Game Paths

The following table lists the standard paths scanned by webMAN MOD for listing the different content types supported.
![image](https://github.com/aldostools/webMAN-MOD/assets/974897/33971f67-c4f5-43a1-aad9-7a0cf3848748)

The ISO folders support a single level of subdirectories, including subfolders on NET folders. Read special notes bellow.

> IMPORTANT: The number of games listed per category (PS3, PS2, PS1, etc.) is limited by the plugin memory configuration. Approximately 100 games per each 64KB allocated. Check the [plugin memory usage](https://github.com/aldostools/webMAN-MOD/wiki/~-Plugin-Memory-Usage) section for more details about the different memory profiles in [`/setup.ps3`](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#idps--mem-setups)

/dev_ms, /dev_cf, /dev_sd are also supported on phat models where it says /dev_usb***
```
GAMES and GAMEZ folders are for PS3 games with decrypted files extracted from BD (aka Jailbreak folders)

GAMEI folder is for PSN games extracted files from PKG files. Name the folders as TITLE ID or Content ID.
```

prepISO (formerly known prepNTFS) adds support for content stored in NTFS, ext2/ext3/ext4 and exFAT devices.

<table>
<tr><td>Content Type<td>Path<td>Video Tutorial</tr>
<tr><td><b>PS3 ISO</b><br>
*.ISO<br>
*.ISO.# (split-ISO)<br>
*.dkey<br>
*.key<br>
<td>/dev_hdd0/PS3ISO<br>
/dev_usb***/PS3ISO<br>
/dev_hdd0/video<br>
/ntfs*/PS3ISO<br>
/net*/PS3ISO<br>
<td>

[![](https://markdown-videos-api.jorgenkh.no/youtube/iSt6VpxE2c8)](https://youtu.be/iSt6VpxE2c8)

</tr>
<tr><td><b>PS3 GAME</b><br>
JB folders
<td>/dev_hdd0/GAMES<br>
/dev_hdd0/GAMEZ => voids /dev_hdd0/game<br>
<br>
/dev_usb***/GAMES<br>
/dev_usb***/GAMEZ<br>
/dev_usb***/GAMES_DUP<br>
<br>
/net*/GAMES<br>
/net*/GAMEZ<td>

[![](https://markdown-videos-api.jorgenkh.no/youtube/TsJZNmthn8Q)](https://youtu.be/TsJZNmthn8Q)

</tr>
<tr><td><b>PS2 ISO</b><br>
*.ISO + *.CONFIG<br>
CFW only<td>
/dev_hdd0/PS2ISO<br>
<br>
/dev_usb***/PS2ISO (this copy the content to hdd0)<br>
/ntfs*/PS2ISO (this copy the content to hdd0)<br>
/net*/PS2ISO (this copy the content to hdd0)<br>
<br>
<u>OPL (Open-PS2-Loader) compatible:</u> (copied to hdd0)<br>
/dev_usb***/CD<br>
/dev_usb***/DVD<br>
/ntfs*/CD<br>
/ntfs*/DVD<br>
<td>

[![](https://markdown-videos-api.jorgenkh.no/youtube/YDxw6ukKIbo)](https://youtu.be/YDxw6ukKIbo)

</tr>
<tr><td><b>PS2 Classics</b><br>
*.BIN.ENC<br>
<br>
Play on HEN & CFW<br>
Require PS2 Classics Launcher<td>
/dev_hdd0/PS2ISO<br>
<br>
/dev_usb***/PS2ISO (this copy the content to hdd0)<br>
/ntfs*/PS2ISO (this copy the content to hdd0)<br>
/net*/PS2ISO (this copy the content to hdd0)<br>
<td>

[![](https://markdown-videos-api.jorgenkh.no/youtube/T5MeNI7OAu4)](https://youtu.be/T5MeNI7OAu4)

</tr>
<tr><td><b>PS2 SingStar discs</b><br>**Requires full edition<td>
/dev_hdd0/PS2DISC<br>/dev_usb***/PS2DISC<br>Extract the PS2 discs as folders in /PS2DISC<br>
Use /mount.ps2&lt;path> to mount the image as /dev_ps2disc<br>
Requires a physical PS2 disc to trigger the insert/eject events
</tr>
<tr><td><b>PSX</b> (aka PS1, PSOne)<br>
CUE/BIN, IMG/CCD, *.ISO, *.MDF<br>
<br>
<sub>CUE/BIN/LSD is supported on Mamba 8.4</li><br>
(LibCrypt Subchannel Data is supported<br>
on native file systems: hdd0/usb/ms/sd/cf)</sub>
<td>
/dev_hdd0/PSXISO<br>
/dev_hdd0/PSXGAMES<br>
<br>
/dev_usb***/PSXISO<br>
/dev_usb***/PSXGAMES<br>
<br>
/ntfs*/PSXISO<br>
/ntfs*/PSXGAMES<br>
<br>
/net*/PSXISO<br>
/net*/PSXGAMES
<td>

[![](https://markdown-videos-api.jorgenkh.no/youtube/VuKTm34xh6A)](https://youtu.be/VuKTm34xh6A)

</tr>
<tr><td><b>PSP ISO</b><br>
*.ISO only<td>
/dev_hdd0/PSPISO<br>
/dev_usb***/PSPISO<br>
<br>
/dev_usb***/ISO (e.g. connect PSP to USB)<br>
<br>
/ntfs*/PSPISO (requires prepISO 1.26 or later)<br>
<br>
/net*/PSPISO (use latest ps3netsrv to mount it)<td>

[![](https://markdown-videos-api.jorgenkh.no/youtube/-So7hhTOh9I)](https://youtu.be/-So7hhTOh9I)

</tr>
<tr><td><b>DVD</b><br>
*.ISO, *.IMG, *.MDF<td>
/dev_hdd0/DVDISO<br>
/dev_usb***/DVDISO<br>
<br>
/ntfs*/DVDISO<br>
/net*/DVDISO<td>

[![](https://markdown-videos-api.jorgenkh.no/youtube/B40iTP2pPQc)](https://youtu.be/B40iTP2pPQc)

</tr>
<tr><td><b>BluRay</b><br>
*.ISO, *.IMG, *.MDF<td>
/dev_hdd0/BDISO<br>
/dev_usb***/BDISO<br>
<br>
/ntfs*/BDISO<br>
/net*/BDISO<td>

[![](https://markdown-videos-api.jorgenkh.no/youtube/E3t5m6DUho8)](https://youtu.be/E3t5m6DUho8)

</tr>
<tr><td><b>PSN games</b><br>
(app_home/PS3_GAME icon is required)<td>
/dev_hdd0/game<br>
/dev_usb***/GAMEI<br>
<br>
/net*/GAMEI<br>
/app_home and /dev_hdd0/game/[Game_ID] are mapped to /dev_bdvd<br>
Note: This folder is read-only.<br>
</tr>
<tr><td><b>Package Files</b> (*.pkg)<td>/dev_hdd0/packages<br>
/dev_usb***/packages<br>
<br>
/ntfs*/packages<br>
/ntfs*/Packages<br>
/ntfs*/PKG<br>
/net*/PKG
<td>
How to Install PS3 PKG Files from exFAT & NTFS USB Drives with Large 4 GB+ PKG Support!

[![](https://markdown-videos-api.jorgenkh.no/youtube/wOxQBuoefQg)](https://youtu.be/wOxQBuoefQg)

</tr>
<tr><td><b>Fake ISO</b> (prepISO)
<td>/ntfs*/VIDEO (*.mp4, *.avi)<br>
/ntfs*/MOVIES (*.mp4, *.avi)<br>
/ntfs*/MUSIC (*.mp3)<br>
/ntfs*/THEME (*.p3t)<br>
/ntfs*/UPDATE (*.PUP)<br>
/ntfs*/BDFILE (*.*)</tr>
<tr><td><b>ROMS</b><td>
/dev_hdd0/ROMS<br>
/dev_usb***/ROMS<br>
<a href="https://github.com/aldostools/webMAN-MOD/wiki/ROMS-Support">See supported ROMS paths</a><br>
<td>

[![](https://markdown-videos-api.jorgenkh.no/youtube/w69yiIGluo4)](https://youtu.be/w69yiIGluo4&t=480s)

</tr>
<table>

SPECIAL NOTES:
- PS2 ISOs require to be encrypted as .BIN.ENC to play them on HEN. Use [PS2 Classics GUI](https://www.psx-place.com/resources/ps2-classics-gui.638/), [multiMAN](https://store.brewology.com/ahomebrew.php?brewid=24) or [Apollo Save Tool](https://store.brewology.com/ahomebrew.php?brewid=321) to encrypt your PS2 ISO.
- PS2 encrypted games require to be launched through the [PS2 Classics Launcher](https://github.com/aldostools/webMAN-MOD/releases/download/1.47.48/PS2_Classics_Launcher.pkg) (aka PS2 Classics Placeholder).
- PS1 games are mounted by default with `ps1_emu.self`. Use the option **ps1_netemu** within `Scan for Content` section of [`/setup.ps3`](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#scan-for-content) or press `R2` while mounting to play PS1 games with `ps1_netemu.self`. PS1 Classics require to unmap the swapped PS1 emulators using /remap.ps3 or unchecking the option **ps1_netemu** and rebooting.
- PS1 games now can use the external bios from `/dev_hdd0/tmp/wm_res/ps1_bios.bin`. The default external bios is PSXONPSP660.BIN, but the file can be replaced renaming the official PSX bios SCPH1001.bin, SCPH7002.bin, etc. to ps1_bios.bin
- PSP games (PSPISO) require to be launched through the [PSP minis Launcher](https://github.com/aldostools/webMAN-MOD/releases/download/1.47.48/PSP_Minis_Launcher.pkg) or [PSP Remaster Launcher](https://github.com/aldostools/webMAN-MOD/releases/download/1.47.48/PSP_Remasters_Launcher.pkg)
- ROMS require [RetroArch](https://store.brewology.com/ahomebrew.php?brewid=152) installed
- Remote ISOs and folder games require [ps3netsrv](https://github.com/aldostools/webMAN-MOD/releases/download/1.47.48/ps3netsrv_20250126.zip) ([other platforms available](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/ps3netsrv#docker-container))
- Extracted GAMES and GAMEI files stored on /dev_usb*** cannot be greater than 4GB due a FAT32 limitation.
- Extracted GAMES containing .666*** files are not supported. Convert them to ISO or use [multiMAN](https://store.brewology.com/ahomebrew.php?brewid=24) or [IRISMAN](https://github.com/aldostools/IRISMAN/releases).
- Subfolders are now permitted on remote [ps3netsrv 20220326](https://github.com/aldostools/webMAN-MOD/wiki/~-PS3-NET-Server) or later. Older versions required single letter subfolders (A, B, C, etc.) or sub-folders with the same name of the ISO.

# Filename Tags Used in Game Mounting
The following tags when included the ISO filenames or game folders will be used to perform automatic tasks when the game is mounted.

<table>
<tr><td>TAG<td>Description</tr>
<tr><td>[auto]<td>Auto-play</tr>
<tr><td>[online]<td>Auto-disable syscalls</tr>
<tr><td>[offline]<td>Auto-disable network</tr>
<tr><td>[gd]<td>Auto-enable external gameDATA</tr>
<tr><td>[raw]<td>Use internal rawseciso to mount the ISO (ntfs) instead of the external plugin</tr>
<tr><td>[net]<td>Use internal netiso to mount the ISO (netiso) instead of the external plugin</tr>
<tr><td>[PS2]<td>PS2 game extracted into a folder in /PS2DISC (needs a physical PS2 disc for disc swap)</tr>
<tr><td>[emu]<td>Mount psx game using ps1_emu (useful if `ps1_netemu` option is checked in /setup.ps3</tr>
<tr><td>[netemu]<td>Mount ps2/psx game using ps1_netemu or ps2_netemu</tr>
<tr><td>[psn]<td>Auto-map /dev_hdd0/game/[GAME_ID] to /dev_bdvd/PS3_GAME (if the folder does not exist)</tr>
<tr><td>[bios]<td>Use external `/dev_hdd0/tmp/wm_res/ps1_bios.bin` on PS1 emulators</tr>
<tr><td>[PAL]<td>Forces PAL video mode on PS1 games NTSC (requires Cobra 8.4 or later)</tr>
<tr><td>[NTSC]<td>Forces NTSC video mode on PS1 games PAL (requires Cobra 8.4 or later)</tr>
<tr><td nowrap>[RSX&lt;Mhz>-&lt;Mhz>]<td>Auto overclock when the game is successfully mounted. e.g. GT5 [RSX650-800].iso<br>First value is GPU Core Clock frequency. The second value (optional) is for GPU VRAM Clock frequency.</tr>
</table>

# Artemis Game Patching Engine

Since build 1.47.41 the Artemis game patching engine is included in the full edition.
To use the option the Artemis setting must be enabled in [`/setup.ps3`](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#webman-games-menu)

The cheats or codelist file must be placed into the same folder of the ISO or in /GAMES or /GAMEZ
The `.ncl` file must be named like the game folder with .ncl appended or like the ISO with the file extension replaced.

NOTE: Configure the file with only the cheats necessary. Otherwise the complete .ncl is executed when Artermis is attached in-game.

Use the [PS3 Artemis Codelist Database](https://ps3.aldostools.org/codelist.html) to configure your game folder.


# ISO Files

The ISO file name should include the extension .ISO or .iso (.BIN, .IMG and .MDF are also supported).

For split or multi-part ISOs, the files must be 4GB or smaller. The extension must be: .ISO.# or .iso.# (where # is 0-63).
All parts are recommended to have the same size, except the last part.

For PS1 games (PSXISO) it is required to include the .CUE or .CCD file for information about the audio tracks.
The ISO must be in MODE2/2352. Other unofficial sector sizes supported are: 2048, 2336, 2448, 2328, 2340, 2368.

PS2 disc images (PS2ISO) are non-encrypted ISO files copied to `/dev_hdd0/PS2ISO`. webMAN MOD can list these games from other devices, but the file always will be copied to the internal HDD when the game is mounted. PS2 games in ISO format only work on PS3 with Custom Firmware installed.

For PS2 Classics, the encrypted disc image the file extension must be .BIN.ENC (all caps). They should be placed also in `/dev_hdd0/PS2ISO`. These games require require to started with the [PS2 Classics Launcher](https://github.com/aldostools/webMAN-MOD/releases/download/1.47.45/PS2_Classics_Launcher.pkg).

PS1 or PS2 disc images using multi .BIN files (or .BIN + .MP3) must be converted to single .BIN/.ISO image + .CUE file. If only the .BIN or .ISO exists (without a CUE file), only the data track (track 01) will be used. Some games fail when the audio tracks are unavailable.

The ISO files stored in exFAT / NTFS need the file .ntfs[***] stored in: `/dev_hdd0/tmp/wmtmp`<br>
These files are created by webMAN MOD full/standard editions (only for PS3ISO, PSXISO, BDISO, DVDISO) or prepISO (all supported folders).

PS3 ISOs encrypted with Redump/3k3y encryption require to be decrypted on using [ps3netsrv 20250126](https://github.com/aldostools/webMAN-MOD/wiki/~-PS3-NET-Server) or later, or use Evilnat CFW 4.90.2 or later.
Use a [.key / .dkey](https://ps3.aldostools.org/dkey.html) file to decrypt the ISO on-the-fly. The .key / .dkey file must have the same file name of the ISO with the extension changed to `.key` or `.dkey` (lowercase)

DVDISO or BDISO can be used to play multimedia content or store files (Data Disc). PKG files stored in exFAT/NTFS are listed as fake BDISO.


# PS2 Config

The CONFIG can be useful not only to make a PS2 game playable, but also to improve the performance or fix glitches, stuttering, etc.

If the file name of the PS2 ISO contains the game id enclosed in brackets, webMAN MOD will search the PS2CONFIG database copied locally in your system and copy it to the PS2ISO folder, if the ISO already don't have one. e.g.
```
/dev_hdd0/PS2ISO/My Game 1 (SLES-12345).ISO
/dev_hdd0/PS2ISO/My Game 2 [SLUS_123.45].iso
/dev_hdd0/PS2ISO/My Game 3 [SLPM12345].BIN.ENC
```
Notice that there is a space before the square bracket or the parenthesis. The game ID must be upper case.

You can disable this feature unchecking the option `Auto CONFIG` found hidden in `Scan for Content` of [`/setup.ps3`](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#scan-for-content)

You can setup the CONFIG manually downloading the file from [https://ps3.aldostools.org/ps2config.html](https://ps3.aldostools.org/ps2config.html) and copying it to the same folder of the ISO with the same file name + `.CONFIG` (in caps). e.g.
```
/dev_hdd0/PS2ISO/My Game.iso
/dev_hdd0/PS2ISO/My Game.iso.CONFIG
```
Custom configuration files can be created using the PS2 CONFIG editor included in [ManaGunZ](https://store.brewology.com/ahomebrew.php?brewid=284).

# Multimedia ISO

webMAN MOD detects when a DVDISO or BDISO contains a multimedia folder and select the corresponding column on XMB (Video, Photo, Music) when the ISO is mounted.
<table>
<th>Folder Name<td>XMB Column<td>Supported File Format by XMB Player
<tr><td>/VIDEO<br>/MOVIES<td>Video<td>AVI, MP4 (H.264/MPEG-4), MPEG, MPEG2 PS/TS, WMV, DIVX, AVCHD (.m2ts / .mts)
<tr><td>/MUSIC<td>Music<td>MP1, MP2, MP3, MP4, WMA, WAV
<tr><td>/PICTURE<br>/PHOTOS<br>/COMICS<br>/EBOOK<br>/MAGAZINE<td>Photo<td>JPEG, PNG, TIFF, BMP, GIF, MPO (stereoscopic "3D" image).
</table>
**The detection is done in this order when the ISO has multiple folders.<br>
e.g. If the VIDEO folder is detected, the Video column is selected after mount the ISO.

# ROMS

The ROMS files should be placed in sub-folders per emulator or system under /ROMS folder. webMAN MOD looks for specific folder names.

Check the [List of supported ROMS paths](https://github.com/aldostools/webMAN-MOD/wiki/ROMS-Support).

Make sure you have the scan devices and the ROMS option checked in [/setup.ps3](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#scan-for-content)
![Scan for Content](https://github.com/aldostools/webMAN-MOD/assets/974897/0caf179b-81e1-42d8-9c48-2646a635576d)

Since version 1.47.46e it's possible to show a custom game name read from `gamelist.txt` placed in the same folder of the ROMS.

This is an example of `gamelist.txt`. Add one game per line:
```
romfile1.ext [description 1]
romfile2.ext [description 2]
romfile3.ext [description 3]
```

# Covers

* [Covers pack for PS3 Games](https://github.com/aldostools/Resources/releases/download/1.0/EP0001-BLES80608_00-COVERS0000000000.pkg)
* [Covers pack for PSX/PS2 Games](https://github.com/aldostools/Resources/releases/download/1.0/EP0001-BLES80608_00-COVERS00000RETRO.pkg)

To create your own covers I highly recommend the [PScoverBOX](https://www.psx-place.com/threads/pscoverbox-1-0-coverbox-generator-for-webman.3186/) by @0_obeWAN

There is [another cover tool](https://www.psx-place.com/threads/rudi-rastelli-releases-ps3-cover-tool-v1-1.3676/) by Rudi Rastelli that can be useful

What sizes w/h in pixels they must have (for both, PSX and PS2 covers)?
The images should be squares due the XML is generate with the icon_notation: `WNT_XmbItemSavePS3`
If the image is too big, too small, too wide or too tall, it will be resized. [PScoverBOX](https://www.psx-place.com/threads/pscoverbox-1-0-coverbox-generator-for-webman.3186/) uses 268x268

As the form factor of the covers varies depending on the game platform, I suggest to use PNG and fill the blank space with transparent pixels to create the square image. PScoverBOX already takes care of this.

<img src="https://i.imgur.com/SQ0heBr.png"><p>

<b>Is there any size limitation?</b><br>
Although images in big resolution look better, they also consume more VSH memory. So I suggest to make the images the smallest possible if you plan to list a large number of games. e.g. 160x160 or smaller

The width & height must be multiple of 4.

<b>Where to place them?</b><br>
webMAN MOD uses several locations. I suggest to use multiMAN's location for covers, so they can be used by multiMAN, IRISMAN, sman, webMAN, webMAN MOD

## For PS1 & PS2
```
/dev_hdd0/game/BLES80608/USRDIR/covers_retro/psx/
```
The file name format for PS1 and PS2 is SLUS_123.45_COV.JPG or .PNG (uppercase)

## For PS3
```
/dev_hdd0/game/BLES80608/USRDIR/covers/
```

Other locations for covers files in `<TITLE ID>.JPG` or `.PNG` format can be:
IMPORTANT: .JPG or .PNG extensions for TITLE ID files must be in uppercase.
```
/dev_hdd0//game/BLES80608/USRDIR/covers
/dev_hdd0/tmp/game_repo/main/covers
/dev_hdd0/game/NPEA00374/USRDIR/covers
/dev_hdd0//game/MANAGUNZ0/USRDIR/covers
/dev_hdd0/GAMES/covers
/dev_hdd0/GAMEZ/covers
/dev_hdd0/tmp/wmtmp
/dev_hdd0/tmp/wmtmp/covers
```

(The double // in the paths is used intentionally to search in hdd0 when the external gameDATA is enabled)

For custom locations the user can define it in COVERS_PATH of the language file.

The file name format is BLES12345.JPG or BLES12345.PNG (uppercase)

webMAN MOD also can list the covers from an online server hosted FREE of cost to the community by @DeViL303. To use this feature select ONLINE COVERS in [`/setup.ps3`](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#webman-games-menu)

It is highly recommended to install multiMAN's cover pack for faster response and reduce server traffic.

## Covers for ISO
The cover file for `PS1, PS2, PS3, PSP, DVD, BD, ROMS, NTFS` must have the same file name of the ISO but with the file extension changed to `.png` or `.jpg` (or upper case). The cover file can be stored in the same folder of the ISO or in `/dev_hdd0/tmp/wmtmp`
```
<path>/<filename of ISO>.png
<path>/<filename of ISO>.jpg
<path>/<TITLE ID of ISO>.JPG or .PNG (uppercase only)
/dev_hdd0/tmp/wmtmp/<filename of ISO>.jpg or .png
/dev_hdd0/tmp/wmtmp/<filename of ISO>.JPG or .PNG
/dev_hdd0/tmp/wmtmp/covers/<filename of ISO>.jpg or .png
/dev_hdd0/tmp/wmtmp/covers/<filename of ISO>.JPG or .PNG
```
It is recommended to include the [TITLE ID] between square brackets in the file name for faster scanning.

examples:
```
/dev_hdd0/PS3ISO/MyGame [BLES12345].jpg
/dev_hdd0/PSXISO/MyGame [SLUS-12345].jpg
/dev_hdd0/PS2ISO/MyGame [SLUS_123.45].jpg
/net0/PSXISO/MyGame.iso.png (can be without .iso too)
/ntfs1/PSXISO/MyGame.png
/dev_usb000/PSXISO/MyGame.jpg
/dev_usb000/PS3ISO/BLES12345.PNG
```

The covers of exFAT / NTFS games are cached automatically in:
`/dev_hdd0/tmp/wmtmp`

## For PS2 Classics (.BIN.ENC)
```
/dev_hdd0/PS2ISO/<filename>.BIN.ENC
/dev_hdd0/PS2ISO/<filename>.BIN.ENC.PNG <= Used as ICON0.PNG when the game is mounted
/dev_hdd0/PS2ISO/<filename>.BIN.ENC.PIC0.PNG <= optional
/dev_hdd0/PS2ISO/<filename>.BIN.ENC.PIC1.PNG <= optional
/dev_hdd0/PS2ISO/<filename>.BIN.ENC.PIC2.PNG <= optional
```

Alternative file names for icons and background
```
/dev_hdd0/PS2ISO/<filename>.PNG <= Used as ICON0.PNG when the game is mounted
/dev_hdd0/PS2ISO/<filename>.PIC0.PNG <= optional
/dev_hdd0/PS2ISO/<filename>.PIC1.PNG <= optional
/dev_hdd0/PS2ISO/<filename>.PIC2.PNG <= optional
```

<b>How they are recognized? If by filename, then how? By GameID (i.e "SLUS12345.png")?</b><br>
Both methods are supported.

If the TITLE ID is included in the file name of the ISO, the cover is searched in the same folder or in the centralized repositories.
If the TITLE ID is not found, the cover is searched in the same path of the ISO as file name + .JPG or PNG (.iso extension is optional)

## Remarks
<b>Is there any 3D overlay like i.e in OPL overlayed 3D disc case?</b><br>
No, I don't know any 3D disc case overlay. <a href="https://github.com/Zarh/ManaGunZ/releases">ManaGunZ</a> can display the cases in real 3D.

[PScoverBOX](https://www.psx-place.com/threads/pscoverbox-1-0-coverbox-generator-for-webman.3186/) includes various nice 2D overlays.
