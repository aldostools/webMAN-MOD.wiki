The easier way to uninstall webMAN MOD is using the menu option webMAN Games > webMAN Setup > Uninstall webMAN MOD.
This option will delete the plugin and the related files & folders used by webMAN MOD, then reboot the system.

Alternatively the plugin can be uninstalled remotely via the web command: http://_PS3-IP-Address_/delete.ps3?uninstall

> **TIP**: Before uninstall the plugin, try reseting the settings to the default values deleting `/dev_hdd0/tmp/wm_config.bin` then reboot.

# Removing the Plugins
To uninstall webMAN MOD manually delete the following plugins:
````
/dev_hdd0/plugins/webftp_server.sprx
/dev_hdd0/plugins/webftp_server_ps3mapi.sprx
/dev_hdd0/plugins/webftp_server_noncobra.sprx
````

Also edit **/dev_hdd0/boot_plugins.txt** to remove these paths from the file.<br>

Additional configuration files used to load plugins are:
````
/dev_hdd0/boot_plugins_dex.txt
/dev_hdd0/boot_plugins_nocobra.txt
/dev_hdd0/boot_plugins_nocobra_dex.txt
/dev_hdd0/boot_plugins_kernel_nocobra.txt
/dev_hdd0/boot_plugins_kernel_nocobra_dex.txt
````

Other plugins that could exist from older versions that should be deleted are:
````
/dev_hdd0/webftp_server.sprx
/dev_hdd0/webftp_server_ps3mapi.sprx
/dev_hdd0/webftp_server_noncobra.sprx
/dev_hdd0/plugins/wm_vsh_menu.sprx
/dev_hdd0/plugins/slaunch.sprx
/dev_hdd0/plugins/raw_iso.sprx
/dev_hdd0/wm_vsh_menu.sprx
/dev_hdd0/slaunch.sprx
/dev_hdd0/raw_iso.sprx
````

# Configuration Folders
Delete the following configuration folders used by webMAN MOD:
````
/dev_hdd0/tmp/wmtmp
/dev_hdd0/tmp/wm_res
/dev_hdd0/tmp/wm_lang
/dev_hdd0/tmp/wm_icons
/dev_hdd0/tmp/wm_combo
/dev_hdd0/tmp/wm_ingame
/dev_hdd0/tmp/extract
/dev_hdd0/xmlhost/game_plugin
/dev_hdd0/plugins/images
````

# Configuration files
The following configuration files can be deleted if they exist:
````
/dev_hdd0/boot_init.txt
/dev_hdd0/autoexec.bat
/dev_hdd0/ingame.bat
/dev_hdd0/onxmb.bat
/dev_hdd0/tmp/wm_config.bin
/dev_hdd0/tmp/wm_noscan
/dev_hdd0/tmp/wm_request
/dev_hdd0/tmp/wm_netdisabled
/dev_hdd0/tmp/wm_vsh_menu.cfg
/dev_hdd0/tmp/log.txt
/dev_hdd0/tmp/art.txt
/dev_hdd0/tmp/art_l2.txt
/dev_hdd0/tmp/art_r2.txt
/dev_hdd0/tmp/art.log
/dev_hdd0/classic_ps2
````

# Customization Folders
The following folders are used by webMAN MOD for XMB customization:
````
/dev_hdd0/tmp/gameboot
/dev_hdd0/tmp/coldboot
/dev_hdd0/tmp/lines
/dev_hdd0/tmp/impose
/dev_hdd0/tmp/psn_icons
/dev_hdd0/tmp/wallpaper
/dev_hdd0/tmp/theme
/dev_hdd0/tmp/earth
/dev_hdd0/tmp/canyon
````

# Related Applications
The following applications can be deleted optionally from XMB (or the folder path)
````
/dev_hdd0/game/BLES80616 <= prepISO
/dev_hdd0/game/RELOADXMB <= Reload XMB
/dev_hdd0/game/PKGLAUNCH <= ROMS/PKG Launcher
/dev_hdd0/game/PS2CONFIG <= PS2 Configs Database
/dev_hdd0/game/PS2U10000 <= PS2 Classics Launcher
/dev_hdd0/game/PSPM66820 <= PSP Minis Launcher
/dev_hdd0/game/PSPC66820 <= PSP Rematers Launcher
/dev_hdd0/game/XMBMANPLS <= XMB Manager Plus (stores webMAN_**.xml in /dev_hdd0/game/XMBMANPLS/USRDIR/FEATURES
````

To remove the content files (PS3ISO, PS2ISO, etc.) refer to the section <a href="https://github.com/aldostools/webMAN-MOD/wiki/Game-Paths-&-Covers">Game Paths & Covers</a>
