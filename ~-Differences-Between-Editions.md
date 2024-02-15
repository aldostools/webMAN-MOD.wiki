# webMAN MOD Editions
webMAN MOD includes 4 editions of the plugin:
* **Rebug/Cobra/PS3MAPI Edition** - The standard version installed by default. Includes the main features.
* **Full Edition** - Includes all the standard features, plus advanced features. The online updater always installs this.
* **Lite Edition** - Includes only the basic features. Uses a reduced memory footprint.
* **Non-Cobra Edition** - Only supports game backups in folder format. Use the versions above if Mamba is used.

In summary: Lite Edition is English only, has no DECR support, supports CEX/DEX 4.82 & later, no scanning for remote games, no debugger, no ps3mapi GUI, limited web commands, exFAT/NTFS games supported only through prepISO. The memory footprint of the Lite Edition is about 400KB smaller than Full / Standard edition.

Since webMAN MOD 1.47.39 use `L1`+`R1`+`△` to switch between Full / Standard and Lite editions without reboot and free over 400KB of VSH memory when the features mentioned above are not used.

Custom editions with specific features added or removed can be built editing [flags.h](https://github.com/aldostools/webMAN-MOD/tree/master/flags)

# Differences Between Editions

<table>
<tr><td valign="top">Full<td valign="top">Lite<td valign="top">Rebug/Cobra/PS3MAPI<td valign="top">nonCobra/CCAPI</tr>
<tr><td valign="top">

* ISO SUPPORT
* REX_SUPPORT

* MULTI23
* NETHOST SUPPORT

* PS3MAPI

* DEX_SUPPORT
* DECR_SUPPORT
<td valign="top">

* ISO SUPPORT


* ENGLISH_ONLY
* NO NETHOST



* DEX_SUPPORT
<td valign="top">

* ISO SUPPORT
* REX_SUPPORT**

* MULTI23
* NET SUPPORT
* PS3MAPI*
* DEX_SUPPORT
<td valign="top">


* NO ISO SUPPORT
* MULTI23
* NO NETHOST
* DEX_SUPPORT
* DECR_SUPPORT</tr>
<tr><td valign="top">

* TOGGLE EDITION
* FIX_GAME
* EXT_GDATA
* COPY_PS3
* DEBUG_MEM
* VIDEO_REC
* LOAD_PRX
* FAKEISO
* BDVD_REGION
* REMOVE_SYSCALLS
* SPOOF_CONSOLEID
* VIRTUAL_PAD
* WM_REQUEST
* PS3_BROWSER
* AUTO_POWER_OFF
* OFFLINE_INGAME
* SYS_ADMIN_MODE
* PKG_LAUNCHER
* PKG_HANDLER
* NOBD_PATCH
* PLAY_MUSIC
* NET_SUPPORT
* DEBUG_XREGISTRY
* FPS_OVERLAY
* MUTE_SND0
<td valign="top">

* TOGGLE EDITION
* EXT_GDATA
* REMOVE_SYSCALLS
* AUTO_POWER_OFF
* OFFLINE_INGAME
* SYS_ADMIN_MODE
* PKG_LAUNCHER
* PKG_HANDLER
<td valign="top">

* TOGGLE EDITION
* FIX_GAME
* EXT_GDATA
* COPY_PS3
* DEBUG_MEM
* VIDEO_REC
* LOAD_PRX
* FAKEISO
* BDVD_REGION
* REMOVE_SYSCALLS
* SPOOF_CONSOLEID
* VIRTUAL_PAD
* WM_REQUEST
* PS3_BROWSER
* AUTO_POWER_OFF
* OFFLINE_INGAME
* SYS_ADMIN_MODE
* PKG_LAUNCHER
* PKG_HANDLER
* EMBED_JS (Rebug)
* NET_SUPPORT
* DEBUG_XREGISTRY
* FPS_OVERLAY
* MUTE_SND0
<td valign="top">

* FIX_GAME
* EXT_GDATA
* COPY_PS3
* DEBUG_MEM
* VIDEO_REC
* LOAD_PRX

* BDVD_REGION
* REMOVE_SYSCALLS
* SPOOF_CONSOLEID
* VIRTUAL_PAD
* WM_REQUEST
* PS3_BROWSER
* AUTO_POWER_OFF

* SYS_ADMIN_MODE

* PKG_HANDLER</tr>
<tr><td valign="top">

* ARTEMIS PATCH ENGINE
* GET_KLICENSEE
* XMB_SCREENSHOT
* SWAP_KERNEL
* WM_CUSTOM_COMBO
* NET3NET4
* PS3NET_SERVER
* PS2_DISC
* NOSINGSTAR
* CALC_MD5
* LAUNCHPAD
* NOBD_PATCH
* PLAY_MUSIC
* PHOTO_GUI
* MOUNT_PNG
* VISUALIZERS
<td valign="top">ARTEMIS PATCH ENGINE
<td><td></tr>
</table>

`USE_INTERNAL_NET_PLUGIN` is now disabled. Requires the external plugin `/dev_hdd0/tmp/wm_res/netiso.sprx`<br>
`USE_INTERNAL_NTFS_PLUGIN` is now disabled. Requires the external plugin `/dev_hdd0/tmp/wm_res/raw_iso.sprx`

For more info about the meaning of these features, refer to the [flags folder](https://github.com/aldostools/webMAN-MOD/tree/master/flags) in the project.

# What Edition Should I Install?

**The full edition.** It has all the features. If you need to free some memory, use `L1`+`R1`+`△` to switch to Lite edition which is also installed. From Lite edition press the same combo to load again the full/standard edition without restart.

By default webMAN MOD installs the standard edition (Rebug/Cobra/PS3MAPI) except if you press `L1` to install the full edition or if the full edition was already installed.

The online updater in `webMAN Games` > `webMAN Setup` > `Update webMAN MOD` always installs the full edition.
