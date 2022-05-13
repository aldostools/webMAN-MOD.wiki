## Custom Menu in webMAN Game
In webMAN MOD's installer we include the following template file:

> [/dev_hdd0/game/UPDWEBMOD/USRDIR/xmb/wm_custom.xml](https://raw.githubusercontent.com/aldostools/webMAN-MOD/master/_Projects_/updater/pkgfiles/USRDIR/xmb/wm_custom.xml)

Edit it to include your own XMB items, favorite games and web commands that you want listed inside webMAN's game list. Copy your modified wm_custom.xml to the root directory of the internal HDD or any USB device (FAT32). The XML will be shown as a new menu in the next refresh of webMAN Games & XMB.

The name "XML" of the menu can changed editing the STR_CUSTOMXML entry in the language files found in /dev_hdd0/tmp/wm_lang

For information about [XMBML coding](https://www.psdevwiki.com/ps3/XMBML_Coding) and [XMBML Functions](https://www.psdevwiki.com/ps3/XMBML_Functions) used in XML queries refer to these links.

## Custom Themes & Icons
webMAN MOD comes with 4 themes packages available in /dev_hdd0/tmp/wm_res:
[wm_theme_standard.pkg](https://store.brewology.com/get/homebrew.php?id=310&fid=2182) by deank / Berion
[wm_theme_rebugification.pkg](https://store.brewology.com/get/homebrew.php?id=310&fid=2179) by Berion
[wm_theme_metalification.pkg](https://store.brewology.com/get/homebrew.php?id=310&fid=2180) by Berion
[wm_theme_flowerification.pkg](https://store.brewology.com/get/homebrew.php?id=310&fid=2181) by @aldostools

These themes update the icons in ``/dev_hdd0/tmp/wm_icons`` and ``/dev_hdd0/game/XMBMANPLS/USRDIR/IMAGES``

If you plan to customize the images, I suggest to create your own theme pkg.

## Custom Skin
webMAN MOD includes 2 GUI skins: webMAN (original) & sMAN GUI (default)

Use ``/setup.ps3`` to choose the GUI that you find more convenient.

The CSS and templates for sMAN GUI can be found in: /dev_hdd0/xmlhost/game_plugin

## Custom Tasks at Start Up
Execute custom tasks like mute coldboot, clean directories, auto-backup files, etc. creating custom scripts in ``/dev_hdd0/boot_init.txt`` or ``/dev_hdd0/autoexec.bat``

Both scripts are execute when webMAN starts, the difference is that boot_init.txt is executed before the services start and autoexec.bat executes later.

/dev_hdd0/onxmb.bat executes every time the XMB is loaded (on startup or when exit a game)


## Custom Combos
Automate tasks that you do often creating custom combos in /dev_hdd0/tmp/wm_combo

A list of the possible combos is listed in [this section](https://github.com/aldostools/webMAN-MOD/wiki/PAD-shortcuts-or-Combos).

## Custom Homepage
Create your own web page with your favorite games and common web commands.
Set it as default home page on PS3 browser or bookmark it on the PC or smart phone.

In ``/setup.ps3`` there is a place to enter that home URL and show it as a button on webMAN's GUI.


## Random XMB resources

webMAN MOD supports displaying custom or random resources stored in the following folders. The resources are mapped automatically when the plugin starts or when a game exits to XMB. Remove or rename the folder if you need to disable the feature.

<table>
<tr><td>RANDOM RESOURCE<td>PATH<td>Files in folder</tr>
<tr><td>boot sound<td>/dev_hdd0/tmp/coldboot<td>1.ac3, 2.ac3, etc.</tr>
<tr><td>XMB waves<td>/dev_hdd0/tmp/lines<td>1.qrc, 2.qrc, etc.</tr>
<tr><td>PS menu screen<td>/dev_hdd0/tmp/impose<td>1.rco, 2.rco, etc.</tr>
<tr><td>PSN icon<td>/dev_hdd0/tmp/psn_icons/1 (2, 3, etc)<td>xmb_plugin_normal.rco + xmb_ingame.rco</tr>
<tr><td>Wallpaper<td>/dev_hdd0/tmp/wallpaper<td>1.png, 2.png, etc.</tr>
<tr><td>Theme<td>/dev_hdd0/tmp/theme<td>1.p3t, 2.p3t, etc.</tr>
<tr><td>Earth animation<td>/dev_hdd0/tmp/earth<td>1.qrc, 2.qrc, etc.</tr>
<tr><td>Canyon animation<td>/dev_hdd0/tmp/canyon<td>1.qrc, 2.qrc, etc.</tr>
</table>

Standalong packages can be downloaded from [Resources](https://github.com/aldostools/Resources/releases/tag/XMB_Randomizers)

## Play Individual Gameboot for Each Game Emulator

[Ultimate Toolbox](https://store.brewology.com/ahomebrew.php?brewid=326) -with the help of webMAN MOD- includes an interesting XMB modification that shows a different gameboot animation depending the game type (PS3, PS1, PS2, PSP) or emulator (NES, SNES, GBA, MAME, etc.)

This feature requires the installation of [Multi Gameboot Mod v1.12](https://www.psx-place.com/threads/ps3-xmb-mod-now-have-individual-gameboots-for-each-emulator-system-homebrew-launched.33240) or later. This MOD is included in [Ultimate Toolbox](https://store.brewology.com/ahomebrew.php?brewid=326)

<div><a href="https://www.youtube.com/watch?v=nYwdPTvZruk"><img src="https://img.youtube.com/vi/nYwdPTvZruk/0.jpg" alt="20 Gameboot Animations Added for Different Disc types and Emulators"></a></div>

