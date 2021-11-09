## Custom Menu in webMAN Games menu
In webMAN MOD's installer we include the following template file:
```
/dev_hdd0/game/UPDWEBMOD/USRDIR/xmb/wm_custom.xml
```
Edit it to include your own XMB items, favorite games and web commands that you want listed inside webMAN's game list. Copy your modified wm_custom.xml to the root directory of the internal HDD or any USB device (FAT32). The XML will be shown as a new menu in the next refresh of webMAN Games & XMB.

The name "XML" of the menu can changed editing the STR_CUSTOMXML entry in the language files found in /dev_hdd0/tmp/wm_lang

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
