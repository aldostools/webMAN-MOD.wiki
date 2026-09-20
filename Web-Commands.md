# About
webMAN MOD allows to navigate the file system and receive remote commands sent through HTTP protocol.
These commands can be sent through custom applications or any Internet browsers on PS3, PC, tablet or smartphone.
 
* From the Internet browser execute http://&lt;ip-address>/&lt;web-commands>
* Multiple commands can be executed in a single query. Separate them using a semicolon (;)
* The maximum length allowed for a http request is 2KB.
* The commands can be called through HTTP, PS3MAPI, FTP server (using SITE command), batch scripts or custom combos.

# Short Paths
As a way to reduce considerably the time and effort needed to type the URLs and web commands in the browser, wMM implements a system of short paths and aliases. If only the folder name is entered, the path is searched in all mounted devices and in common directories (`/dev_hdd0/game` and `/dev_hdd0/tmp`)

Additionally DeViL303 found that just entering 0 in the PS3 browser acts as alias for http://localhost

Here are various examples of short paths:
```
0/res = http://localhost/dev_blind/vsh/resource
0/mod = http://localhost/dev_blind/vsh/module
0/xmb = http://localhost/dev_blind/vsh/resource/explore/xmb
0/xml = http://localhost/dev_hdd0/xmlhost/game_plugin
0/cov = http://localhost/dev_hdd0//game/BLES80608/USRDIR/covers
0/cvr = http://localhost/dev_hdd0//game/BLES80608/USRDIR/covers_retro/psx
0/pkg = http://localhost/dev_hdd0/packages
0/tmp = http://localhost/dev_hdd0/tmp
0/wmtmp = http://localhost/dev_hdd0/tmp/wmtmp
0/home = http://localhost/dev_hdd0/home
0/exdata = http://localhost/dev_hdd0/exdata (if not found, it will search usb0, usb1, etc.)
0/GAMES = http://localhost/dev_hdd0/GAMES
0/PS3ISO = http://localhost/dev_hdd0/PS3ISO
0/PS2ISO = http://localhost/dev_hdd0/PS2ISO
0/PSXISO = http://localhost/dev_hdd0/PSXISO
0/BLES80608 = http://localhost/dev_hdd0/game/BLES80608
```
IMPORTANT: The short paths work in the file manager, several web commands and FTP. However, in operations that write/delete/rename files the full path is required.

Use `$USERID$` in the paths as placeholder to copy/rename/delete files in the current user home path.


# Batch Scripts

The following commands are supported by webMAN's batch script files (text files with extension .bat) and the startup script commands: /dev_hdd0/boot_init.txt (runs when the plugin is loaded) and /dev_hdd0/autoexec.bat (runs after ftp/http servers)<br>
<br>
Note: The batch script files can be launched manually or via combo with /play.ps3&lt;path>.bat

Since `1.47.46h` the batch scripts support loops & multiple script commands in one line separated by semi-color (;).
```SQL
# Example of multi commands in one line
while count 3
  if login; popup 'User is logged‎‎‎‎‎‎‎‎‎ in'; continue; end
  if logout; popup 'User is logged out'; break; end
loop
```

The following script are executed automatically on events:
<table>
<tr><td><b>Script</b><td><b>Event</b></tr>
<tr><td>/dev_hdd0/boot_init.ini<td>plugin was loaded</tr>
<tr><td>/dev_hdd0/autoexec.bat<td>services were started</tr>
<tr><td>/dev_hdd0/onxmb.bat<td>VSH was loaded / returned to XMB</tr>
<tr><td>/dev_hdd0/ingame.bat<td>Game was started</tr>
<tr><td>/dev_hdd0/tmp/wm_ingame/&lt;titleid>.bat<td>Game id was started</tr>
</table>

Script commands:
```
# remmark

if / else if / else / end if 🢤 block of commands for conditional execution
  if exist <path>
  if L1
  if R1
  if titleid <titleid / pattern>
  if firmware <version>
  if Cobra / noCobra / Mamba / PS3HEN / Debug / DEX
  if login / logout / singleUser
  if xmb / ingame
  if count <value>
  if copying/mounting
  if not <condition>
  abort if exist <path>
  abort if not exist <path>

while <if-condition> / loop 🢤 nested loops are not supported
continue / break 🢤 change loop flow

:label
goto label
call <script-file> 🢤 local file or url to remote http server text file

map <path>=<path> / map <path>,<path>
unmap <path>

md <path>
del <path>
ren <path>=<dest> 🢤 rename source to destination path
move <path>=<dest> / move <path>,<dest> 🢤 move files from source path to destination path
copy <path>=<dest> / copy <path>,<dest> 🢤 skip the files that already exist with the same file size.
fcopy <path>=<dest> / fcopy <path>,<dest> 🢤 replace the files with the same file size.
cpbk <path>=<dest> / fcopy <path>,<dest> 🢤 rename source to source + .bak after copy to destination path
swap <path1>=<path2> / swap <path1>,<dest2>
list <path>=<output-file> / list <path>,<output-file> 🢤 search files. Output: /dev_hdd0/tmp/wmtmp/filelist.txt

wait <1-255 secs>
wait <path> 🢤 wait for path. e.g. wait until file USB drive is mounted (timeout 5 secs)
lwait <path> 🢤 long wait (timeout 30 secs)

logfile <path> 🢤 Sets the file name for the log file
log debug  🢤 enable logging of script code execution to log file
log <text> 🢤 Writes a text to the log file (use with @info tag)

popup <text> 🢤 show popup notification
beep1 / beep2 / beep3 / beep4 / ... / beep9
mute coldboot 🢤 mutes the cold boot sound
```
>[!IMPORTANT]
>All web commands can be used in the script:
>```
>e.g. /mount.ps3<path>
`copy`, `fcopy`, `move`, `del`, `ren` now support wildcard like /dev_hdd0/folder/*.ext and recursive subfolders scan.

The batch script should be smaller than 64KB and less than 1000 lines.

The script requires a blank line at the end of the file. Otherwise the last line will be ignored.


# List of Web Commands
## General
<b>/&lt;full-path></b> - browse path in file manager<br>

<b>/&lt;short-path></b> - shortcut to path in file manager (e.g. /BLES80608 browse multiMAN)<br>

<b>/&lt;full-path>?&lt;name></b> - browse path in file manager & list only files/folders having name<br>
<b>/&lt;full-path>/*&lt;name></b> - find all files in path and subdirs that contain the text &lt;name> in the file name.<br>
* A text file with the list of files found will be created in /dev_hdd0/tmp/wmtmp/filelist.txt<br>
(until 2 wildcards can be used for file search)<br>

<b>/&lt;folder-name></b> - Shortcut to /dev_hdd0/game/&lt;folder> or /dev_hdd0/&lt;folder><br>
(first search in path of current page, "home url" found in [/setup.ps3](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#idps--mem-setup) and in /dev_hdd0/xmlhost/game_plugin)<br>
```
Both ftp and web services and many web commands support short path aliases. e.g:
Use ftp://192.168.xx.xx/res to mount /dev_blind & access /dev_blind/vsh/resource
Use ftp://192.168.xx.xx/tmp to go to folder /dev_hdd0/tmp
Other aliases are: /cov, /cvr, /mod, /pkg, /xmb, /xml, /PS3ISO, /GAMES, /ROMS, /BLES80608, etc.
```
<b>/setup.ps3</b> - [webMAN MOD settings](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options)<br>
<b>/setup.ps3?</b> - reset settings<br>
<b>/setup.ps3!</b> - reload settings from /dev_hdd0/tmp/wm_config.bin<br>
<b>/setup.ps3@&lt;offset>=&lt;value>|&lt;offset>:&lt;text>|...</b> - update settings in memory & file ([settings offsets](https://github.com/aldostools/webMAN-MOD/blob/master/include/init/wm_config.h))<br>
Use `^=` xor, `&=` and, `|=` or, `+=` add, `-=` substract, `@=` max cycle (add 1; reset to 0 if exceeds the max value)

<b>/index.ps3</b> - list games in an HTML grid<br>
<b>/index.ps3?&lt;text></b> - list games containing the text<br>
<b>/index.ps3?&lt;path></b> - list games stored on the specified path (e.g. /dev_hdd0/GAMES)<br>
<b>/index.ps3?&lt;path>?&lt;text>  search game by path and name<br>

<b>/games.ps3</b> - list games in the Coverflow slider (mobile GUI or DeViL303's GUI for PS3)<br>
<b>/games.ps3?&lt;text></b> - list games containing the text<br>
<b>/games.ps3?&lt;path></b> - list games stored on the path (e.g. /dev_hdd0/GAMES)<br>
<b>/games.ps3?usr=&lt;n></b> - list games for extended content profile &lt;n> = 0, 1, 2, 3, 4, 5<br>

<b>/sman.ps3</b> - Show web interface using sMAN's GUI<br>

<b>/refresh.ps3</b> - rescan the games and refresh XML (restart VSH, return to XMB or restart the console to see the changes)<br>
<b>/refresh.ps3$</b> - rescan the games and refresh XML showing persistent notification about the scan progress<br>
<b>/index.ps3?html</b> - rescan the games and refresh list in the HTML grid<br>
<b>/index.ps3?launchpad- rescan the games and refresh list in the LaunchPad list (XMB)<br>

<b>/refresh.ps3?cover=&lt;mode></b> - same as /refresh.ps3 but specifying the cover type<br>
<b>/index.ps3?cover=&lt;mode></b> - same as /index.ps3?html but specifying the cover type<br>
<b>/games.ps3?cover=&lt;mode></b> - same as /games.ps3 but specifying the cover type<br>
```
The cover modes are: icon0, online, mm, disc or none. The default is multiMAN mode.
Use ?cover=<mode> as the last parameter if other parameters are used.
```
<b>/reloadxmb.ps3</b> - Reloads XMB by logging out the user & logging in again. From version 1.46.47f and later.<br>
<b>/reloadxmb.ps3?</b> - Reloads XMB when the app RELOADXMB is installed & show /index.ps3<br>
<b>/refresh.ps3?xmb</b> - Scan for content and reload XMB if the app is installed<br>
(The app /dev_hdd0/game/RELOADXMB/USRDIR/EBOOT.BIN must exist / install Reload_XMB.pkg)<br>

<b>/refresh.ps3?ntfs</b> - refresh NTFS volumes and show NTFS volumes<br>
<b>/refresh.ps3?prepntfs</b> - refresh NTFS volumes & scan ntfs ISOs (clear cached files)<br>
<b>/refresh.ps3?prepntfs(0)   refresh NTFS volumes & scan ntfs ISOs (keep cached files)<br>

<b>/restart.ps3</b> - restart the PS3 console (content is not scanned on startup)<br>
<b>/restart.ps3?0</b> - restart the PS3 console and allow scan content on startup<br>
<b>/restart.ps3?&lt;mode>$  Sets the mode indicated as the default restart mode for /restart.ps3<br>
<b>/restart.ps3?min</b> - restart the PS3 console and show the min version<br>

<b>/reboot.ps3</b> - hard reboot<br>
<b>/reboot.ps3?soft</b> - soft reboot<br>
<b>/reboot.ps3?hard</b> - hard reboot<br>
<b>/reboot.ps3?quick</b> - quick reboot (load LPAR id 1)<br>
<b>/reboot.ps3?vsh</b> - reboot using VSH command (same as /restart.ps3)<br>

<b>/shutdown.ps3</b> - shutdown the PS3 console<br>

<b>/quit.ps3</b> - Stops webMAN MOD and sets ps2 fan control mode (fixed fan speed set in setup.ps3)<br>
<b>/quit.ps3?0</b> - Stops webMAN MOD and restores syscon fan control mode<br>
<b>/quit.ps3?1</b> - Stops webMAN MOD and sets fan control to ps2 mode (manual speed)<br>
<b>/quit.ps3/&lt;prx-path></b> - unloads webMAN MOD and loads another VSH plugin<br>
<b>/quit.ps3?unload</b> - Stops webMAN MOD and force unload it from memory (may freeze some consoles)<br>

## Temperature Monitoring

<b>/cpursx.ps3</b> - show system info (cpu/rsx temperature, free memory, idps, game title, etc.)<br>

<b>/cpursx.ps3?fan=&lt;speed></b> - set the fan speed in % (0=SYSCON, 1=DYN/MANUAL, 2=AUTO)<br>
<b>/cpursx.ps3?max=&lt;celcius></b> - set the target temperature for dynamic fan controller<br>
<b>/cpursx.ps3?man</b> - set the fan controller to manual mode (fixed fan speed)<br>
<b>/cpursx.ps3?dyn</b> - set the fan controller to dynamic fan mode (target temperature)<br>
<b>/cpursx.ps3?auto</b> - set the fan controller to auto #2 mode<br>
<b>/cpursx.ps3?sys</b> - set the fan controller to SYSCON mode<br>
<b>/cpursx.ps3?mode</b> - switch the fan controller between manual mode and dynamic mode<br>
<b>/cpursx.ps3?up</b> - increase fan speed (manual mode) or target temperature (auto mode)<br>
<b>/cpursx.ps3?dn</b> - decrease fan speed (manual mode) or target temperature (auto mode)<br>

<b>/dev_hdd0/xmlhost/game_plugin/cpursx.html chart with CPU / RSX / FAN statistics for the session<br>

<b>/tempc.html</b> - Web GUI for monitor temperatures in Celcius on smartphones / tablets<br>
<b>/tempf.html</b> - Web GUI for monitor temperatures in Fahrenheit on smartphones / tablets<br>

<b>/fixclock.ps3</b> - fix PS3 date/time using real time clock from [aldostools.org](http://aldostools.org/date.php)<br>
<b>/fixclock.ps3?2025-11-11</b> - sets specific date in ISO format<br>
<b>/fixclock.ps3?2025-11-11 23:59:59</b> - sets specific date/time in ISO format<br>
<b>/fixclock.ps3?E2EA0BE8548000</b> - sets specific date in hex format (e.g. 2024-12-24)<br>

## Overclocking
<b>/gpuclock.ps3</b> - show GPU Core and GPU VRAM Clock 1 & 2 speeds<br>
<b>/gpuclock.ps3?&lt;mhz>|&lt;mhz></b> - set GPU Core and GPU VRAM Clock 1 speeds (Mhz range: 300-1200)<br>
<b>/gpuclock.ps3?&lt;mhz>|&lt;mhz>|&lt;mhz></b> - set GPU Core and GPU VRAM Clock 1 & 2 speeds (Mhz range: 300-1200)<br>
<b>/gpuclock.ps3?&lt;mhz></b> - set GPU Core Clock speed (Mhz range: 300-1200)<br>
<b>/memclock.ps3?&lt;mhz></b> - set GPU VRAM Clock 1 speed (Mhz range: 300-1200)<br>
<b>/memclock2.ps3?&lt;mhz></b> - set GPU VRAM Clock 2 speed (Mhz range: 300-1200)<br>

> [!TIP]
> Use `/gpuclock.ps3?<mhz>|<mhz>|<mhz>` in autoexec.bat, onxmb.bat or ingame.bat to overclock the PS3 when the system starts, when a game start or when the system returns to XMB

## Mount & play
<b>/mount.ps3/&lt;path></b> - mount path or ISO as /dev_bdvd<br>

<b>/mount.ps3?&lt;uri></b> - open an url in the PS3 browser (e.g. used to open page in autoboot)<br>
<b>/mount_ps3/&lt;path></b> - mount path or ISO as /dev_bdvd and close response page (mount from XMB)<br>
<b>/mount.ps3/&lt;path>?gm=&lt;num></b> - Specify which folder PS3_GMxx to mount in /app_home for multi-game ISO<br>
*mount_ps3 also bypasses the check that prevents the mounting files in-game<br>

Hold `✖` to force auto-play the game mounted from XMB / Hold `◯` to cancel auto-play<br>

<b>/mount.ps3?&lt;text></b> - search game by text & mount it if only 1 match is found<br>
<b>/mount.ps3?&lt;path>?&lt;text> </b> - search game by path and name & mount it if only 1 match is found<br>
<b>/mount.ps3/&lt;path>[?random=&lt;x>[&emu={ ps1_netemu.self / ps1_emu.self / ps2_netemu.self / ps2_emu.self }][offline={0/1}]<br>
<table>
<tr><td>File name<td>TAG</tr>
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
<tr><td>[RSX&lt;mhz>|&lt;mhz>]<td>Set GPU Core and GPU VRAM Clock 1 & 2 speeds for the mounted game (Mhz range: 300-1200)</tr>
</table>
<b>/mount.ps3/&lt;dev-name>&name=CELL_FS_&lt;device>&fs=CELL_FS_&lt;file_system></b> - mounts new device<br>

<b>/mount.ps3/unmount</b> - unmount game from /dev_bdvd<br>
<b>/mount.ps3/unmount/&lt;dev-name></b> - unmount device<br>

<b>/mount.ps2/&lt;path></b> - mount extracted PS2 game folder as /dev_ps2disc (for SingStar</b> - req. real PS2 disc for disc swap)<br>
<b>/mount.ps2/unmount</b> - unmount game from /dev_ps2disc<br>

<b>/fixgame.ps3/&lt;path></b> - fix min system version in EBOOT and PARAM.SFO (fw 4.21+)<br>
<b>/fixgame.ps3$abort</b> - abort a game fix in progress<br>

<b>/play.ps3</b> - start the game mounted on the disc icon from XMB (Game column)<br>
<b>/play.ps3/&lt;path></b> - mount a game and start its disc icon from XMB (Game column)<br>
<b>/play.ps3/&lt;script-path></b> - execute script. path must be a .txt or .bat file<br>
<b>/play.ps3?&lt;titleid></b> - mount npdrm game and start game from app_home icon (e.g NPUB12345, etc.)<br>
<b>/play.ps3?&lt;search-name></b> - start a game found by name or path<br>
<b>/play.ps3?&lt;appname></b> - play movian, multiman, retroArch, rebug toolbox or remoteplay<br>
<b>/play.ps3?snd_&lt;name></b> - play the rco sound in system_plugin<br>

<b>/eject.ps3</b> - eject physical disc from tray<br>
<b>/insert.ps3</b> - insert physical disc into bd drive<br>

<b>/xmb.ps3$eject</b> - ejects emulated disc image<br>
<b>/xmb.ps3$insert</b> - re-insert emulated disc image<br>
<b>/xmb.ps3$eject/dev_usb###</b> - fake eject of usb device<br>
<b>/xmb.ps3$insert/dev_usb###</b> - fake re-insert of usb device<br>

<b>/xmb.ps3$exit</b> - exit game to XMB<br>
<b>/xmb.ps3$reloadgame</b> - reload PS3 game<br>

<b>/extgd.ps3</b> - toggle external game data (map `/dev_hdd0/game` to `/dev_usbxxx/GAMEI`)<br>
<b>/extgd.ps3?status</b> - show gameDATA status<br>
<b>/extgd.ps3?enable</b> - enable external game data (map `/dev_hdd0/game` to `/dev_usbxxx/GAMEI`)<br>
<b>/extgd.ps3?disable</b> - disable external game data (restore `/dev_hdd0/game`)<br>

<b>/remap.ps3</b> - clear all current mapped paths (except xmb proxy mapping)<br>
<b>/remap.ps3/&lt;path>&to=&lt;destination></b> - remap a file/folder to another path (cobra only)<br>
<b>/remap.ps3?src=&lt;path>&to=&lt;destination></b> - same as above (another syntax)<br>
<b>/unmap.ps3/&lt;path></b> - unmap a remapped file/folder<br>
<b>/unmap.ps3?src=/&lt;path></b> - unmap a remapped file/folder<br>

<b>/app_home.ps3?&lt;path></b> - sets a path to ★ app_home/PS3_GAME or ★ PlayStation<br>
<b>/app_home.ps3</b> - resets ★ app_home/PS3_GAME to the default mappings (same as `SELECT`+`🞅`)<br>

<b>/net0</b> - remote shared folder of [ps3netsrv](https://github.com/aldostools/webMAN-MOD/wiki/~-PS3-NET-Server) (also /net1 to /net4)<br>
<b>/dev_hdd1</b> - mounts /dev_hdd1<br>
<b>/dev_ntfs0</b> - mounts ntfs device<br>

## Stealth & PSN
<b>/setidps.ps3mapi</b> - change idps/psid using ps3mapi<br>

<b>/idps.ps3</b> - dumps idps & act.dat of current user to root of /dev_usb000 or /dev_hdd0<br>
<b>/idps.ps3/&lt;path></b> - dumps idps to the specified path & file name<br>
<b>/psid.ps3</b> - dumps psid & act.dat of current user to root of /dev_usb000 or /dev_hdd0<br>
<b>/psid.ps3/&lt;path></b> - dumps psid to the specified path & file name<br>
<b>/consoleid.ps3</b> - dumps idps, psid & act.dat of current user to root of /dev_usb000 or /dev_hdd0<br>

<b>/xmb.ps3$show_idps</b> - show idps/psid (same as R2+O)<br>

<b>/syscall8.ps3mapi</b> - manage cobra & ps3mapi syscall modes<br>
<b>/syscall.ps3mapi</b> - manage syscalls<br>

<b>/syscall.ps3?&lt;[syscall-number](https://www.psdevwiki.com/ps3/LV2_Functions_and_Syscalls)>|0x&lt;hex-value>|&lt;decimal-value>|&lt;string-value><br>
```
http://localhost/syscall.ps3?392|0x1004|0x07|0x036 - example of beep
http://localhost/syscall.ps3?837|CELL_FS_UTILITY:HDD1|CELL_FS_FAT|/dev_hdd1|0|0|0|0
http://localhost/syscall.ps3?838|/dev_hdd1|0|1 - example of unmount hdd1
```
<b>/xmb.ps3$disable_syscalls</b> - disable CFW syscalls<br>
<b>/xmb.ps3$disable_syscalls?ccapi</b> - disable CFW syscalls (keeping ccapi syscalls)<br>
<b>/syscall.ps3mapi?sce=1</b> - re-enable CFW syscalls if it's allowed<br>

If PS3MAPI is enabled in XMB/In-Game PAD Shortcuts section, syscall 8 remains enabled (fake disabled) and games can be mounted.<br>
If PS3MAPI is disabled all CFW syscalls are fully disabled and PS3MAPI server is not loaded.<br>

<details>
<summary>/netstatus.ps3 - list of commands</summary>
<b>/netstatus.ps3</b> - toggle network access in registry<br>
<b>/netstatus.ps3?</b> - show network status<br>
<b>/netstatus.ps3?1</b> - enable network access in registry<br>
<b>/netstatus.ps3?0</b> - disable network access in registry<br>

<b>/netstatus.ps3?ftp</b> - is ftp server running?<br>
<b>/netstatus.ps3?netsrv</b> - is local ps3netsrv running?<br>
<b>/netstatus.ps3?ps3mapi</b> - is ps3mapi server running?<br>
<b>/netstatus.ps3?artemis</b> - is artemis engine running?<br>

<b>/netstatus.ps3?start-ftp</b> - start ftp server<br>
<b>/netstatus.ps3?start-netsrv</b> - start net server<br>
<b>/netstatus.ps3?start-ps3mapi</b> - start ps3mapi server<br>
<b>/netstatus.ps3?start-artemis</b> - start artemis engine<br>
<b>/netstatus.ps3?start</b> - start ps3mapi+net+ftp servers+artemis<br>

<b>/netstatus.ps3?stop-ftp</b> - stop ftp server<br>
<b>/netstatus.ps3?stop-netsrv</b> - stop net server<br>
<b>/netstatus.ps3?stop-ps3mapi</b> - stop ps3mapi server<br>
<b>/netstatus.ps3?stop-artemis</b> - stop artemis engine<br>
<b>/netstatus.ps3?stop</b> - stop ps3mapi+net+ftp servers+artemis<br>

<b>/netstatus.ps3?reset-ftp</b> - restart ftp server<br>
<b>/netstatus.ps3?reset-netsrv</b> - restart net server<br>
<b>/netstatus.ps3?reset-ps3mapi</b> - restart ps3mapi server<br>
<b>/netstatus.ps3?reset-artemis</b> - restart artemis engine<br>
<b>/netstatus.ps3?reset</b> - restart ps3mapi+net+ftp servers+artemis<br>

<b>/netstatus.ps3?ip=&lt;ip-address></b> - set system ip address<br>
<b>/netstatus.ps3?route=&lt;ip-address></b> - set router ip address<br>
<b>/netstatus.ps3?mask=&lt;net-mask></b> - set network mask<br>
<b>/netstatus.ps3?dns1=&lt;ip-address></b> - set primary dns<br>
<b>/netstatus.ps3?dns2=&lt;ip-address></b> - set secondary dns<br>
</details>

<b>/xmb.ps3$block_servers</b> - block online servers (requires LV1 poke)<br>
<b>/xmb.ps3$restore_servers</b> - restore blocked servers<br>

## Files
<b>/stat.ps3/&lt;path></b> - Gets folder size and files/dirs count<br>

<b>/stat.ps3/dev_hdd0/GAMES/&lt;name>&id=&lt;title_id></b> - Compare files in /dev_hdd0/game and symlink the common files<br>

<b>/copy.ps3/&lt;path></b> - copy bdvd to hdd, usb/bdvd file/folder to hdd or hdd file/folder to usb000<br>
<b>/copy.ps3/&lt;path>&to=&lt;destination></b> - copy file or folder to destination path<br>
<b>/copy.ps3/&lt;path>&to=&lt;destination>?restart.ps3</b> - copy file or folder to destination path, then restart the console<br>
<b>/copy.ps3$abort</b> - abort a copy in progress (cancel ?restart.ps3 if the parameter was used)<br>
```
NOTE: /copy.ps3 does not overwrite existing files with the same file size. /copy_ps3 always overwrites.
If the source & destination files are in /dev_hdd0, a symbolic link is used for faster copy. To force copy use //dev_hdd0.
```
<b>/copy_ps3/&lt;path></b> - force copy files from bdvd to hdd, usb/bdvd file/folder to hdd or hdd file/folder to usb000<br>
<b>/copy_ps3/&lt;path>&to=&lt;destination></b> - force copy file or folder to destination path<br>
<b>/copy_ps3/&lt;path>&to=&lt;destination>?restart.ps3</b> - force copy file or folder to destination path, then restart the console<br>
```
<path> now support wildcards like /dev_hdd0/folder/*.ext (multiple * are not supported)
```
<b>/copy.ps3/net0/`***PS3***`/&lt;anyfolder></b> - Create a Bluray ISO in hdd0 from a remote folder<br>
<b>/copy.ps3/net0/`***PS3***`/&lt;anyfolder>&to=&lt;path/file.iso></b> - Create a Bluray ISO from a remote folder<br>
<b>/copy.ps3/net0/`***DVD***`/&lt;anyfolder></b> - Create a DVD ISO in hdd0 from a remote folder<br>
<b>/copy.ps3/net0/`***DVD***`/&lt;anyfolder>&to=&lt;path/file.iso></b> - Create a DVD ISO from a remote folder<br>

TIP: Use `/copy.ps3/net0/PS3ISO/filename.iso` to make a local *decrypted backup* of the remote ISO images encrypted with redump or 3k3y keys.

<b>/cpy.ps3/&lt;path></b> - store path for copy operation using /paste.ps3<br>
<b>/cut.ps3/&lt;path></b> - store path for move operation using /paste.ps3<br>
<b>/paste.ps3/&lt;destination></b> - copy or move file/folder to destination path<br>

<b>/delete_ps3/&lt;path></b> - delete files in path (non recursive)<br>
<b>/delete.ps3/&lt;path></b> - delete file, folder and subfolders<br>
<b>/delete_ps3/&lt;path>?restart.ps3</b> - delete files in path (non recursive), then restart the console<br>
<b>/delete.ps3/&lt;path>?restart.ps3</b> - delete file, folder and subfolders, then restart the console<br>
```
Note: <path> now support wildcards like /dev_hdd0/folder/*.ext (multiple * are not supported)
```
<b>/delete.ps3?history</b> - delete history files<br>
<b>/delete.ps3?wmconfig</b> - delete /dev_hdd0/tmp/wmconfig.bin<br>
<b>/delete.ps3?wmtmp</b> - delete /dev_hdd0/tmp/wmtmp<br>
<b>/delete.ps3?wmreset</b> - delete /dev_hdd0/tmp/wmtmp and /dev_hdd0/tmp/wmconfig.bin<br>
<b>/delete.ps3?uninstall</b> - delete files & folders installed by webMAN MOD<br>

<b>/trunc.ps3/&lt;file-path></b> - truncate the content of a file<br>
<b>/trunc.ps3/&lt;directory-path></b> - truncate the content of all files in a directory and subdirectories<br>
<b>/trunc.ps3/&lt;path>/&lt;wildcard-pattern></b> - truncate the content of a file that match the pattern<br>

<b>/rename.ps3/&lt;path>|&lt;destination></b> - rename/move a file/folder to destination path<br>
<b>/rename.ps3/&lt;path>&to=&lt;destination></b> - rename/move a file/folder to destination path<br>
<b>/rename.ps3/&lt;path>|&lt;destination>?restart.ps3</b> - rename/move a file/folder to destination path, then restart the console<br>
<b>/rename.ps3/&lt;path>&to=&lt;destination>?restart.ps3</b> - same as above<br>

<b>/move.ps3/&lt;path1>|&lt;path2></b> - move path1 to path2<br>
<b>/move.ps3/&lt;path1>&to=&lt;path2></b> - move path1 & path2<br>
<b>/move.ps3/&lt;path1>|&lt;path2>?restart.ps3</b> - move path1 & path2, then restart the console<br>
<b>/move.ps3/&lt;path1>&to=&lt;path2>?restart.ps3</b> - same as above<br>
<b>/move.ps3/&lt;path1>/*&lt;text>&to=&lt;path2></b> - move all files in path1 containing text to path2<br>

<b>/swap.ps3/&lt;file1>|&lt;file2></b> - swap files file1 & file2<br>
<b>/swap.ps3/&lt;file1>&to=&lt;file2></b> - swap files file1 & file2<br>
<b>/swap.ps3/&lt;file1>|&lt;file2>?restart.ps3</b> - swap files file1 & file2, then restart the console<br>
<b>/swap.ps3/&lt;file1>&to=&lt;file2>?restart.ps3</b> - same as above<br>

<b>/edit.ps3/&lt;path></b> - edit text file (limited up to 1300 bytes or less)<br>
<b>/edit.ps3?f=&lt;path>&t=&lt;text></b> - create/save a file<br>
IMPORTANT: if the file contains too many special characters, the file could be truncated. A .bak file is created on save.<br>

<b>/artemis.ps3</b> - start artermis & open codelist file<br>
<b>/artemis.ps3/&lt;ncl-path></b> - starts Artemis patch engine & edit /dev_hdd0/tmp/art.txt (limited up to 1300 bytes or less)<br>
<b>/artemis.ps3?f=&lt;ncl-file>&t=&lt;code></b> - start artermis & saves codelist to file<br>
<b>/artemis.ps3?attach</b> - start artermis & attach game process<br>
<b>/artemis.ps3?detach</b> - start artermis & detach game process<br>

<b>/view.ps3/&lt;file-path></b> - View the content of SFO files. View other files in binary format (hex viewer)<br>
<b>/view.ps3/&lt;file-path>?&lt;field>=&lt;value></b> - Change the value of a field in SFO file.<br>
<b>/view.ps3/&lt;file-path>?&lt;field>&=&lt;hex value></b> - Apply 'and' value to a field in SFO file.<br>
<b>/view.ps3/&lt;file-path>?&lt;field>|=&lt;hex value></b> - Apply 'or' value to a field in SFO file.<br>
<b>/view.ps3/&lt;file-path>?&lt;field>^=&lt;hex value></b> - Apply 'xor' value to a field in SFO file.<br>
<b>/view.ps3/&lt;file-path>?&lt;field>+=&lt;hex value></b> - add value to field value in SFO file<br>
<b>/view.ps3/&lt;file-path>?&lt;field>-=&lt;hex value></b> - substract value from field value in SFO file<br>
<b>/view.ps3/&lt;file-path>?&lt;field>@=&lt;max value></b> - add 1 to field value in SFO file. reset to 0 if exceed max value<br>

<b>/hexview.ps3/&lt;file-path></b> - view file in binary format (hex viewer)<br>
<b>/hexview.ps3/&lt;file-path>&offset=</b>&lt;offset> - view file starting from offset<br>
<b>/hexview.ps3/&lt;file-path>&offset=</b>&lt;offset><b>&data=</b>&lt;new-value> - write bytes & view file in hex format<br>
<b>/hexview.ps3/&lt;file-path>&offset=</b>&lt;offset><b>&find=</b>&lt;value> - find value in file starting from offset<br>

<b>/write.ps3/&lt;path>&t=</b>&lt;text> - creates a text file, use | (pipe character) for line break<br>
<b>/write_ps3/&lt;path>&t=</b>&lt;text> - adds text to file or create a new one, use | (pipe character) for line break<br>
<b>/write.ps3/&lt;path>&t=</b>&lt;text><b>&line=</b>&lt;num> - overwrite specific line in a text file, use | (pipe character) for line break<br>
<b>/write_ps3/&lt;path>&t=</b>&lt;text><b>&line=</b>&lt;num> - insert line(s) to text file in a line position, use | (pipe character) for line break<br>
<b>/write.ps3/&lt;path>&t=</b>&lt;text><b>&find=</b>&lt;code> - insert &lt;text> before &lt;code> if &lt;text> is not found<br>
<b>/write.ps3/&lt;path>&pos=</b>&lt;offset>&t=</b>&lt;hex> - patch a file with binary data (you must know the offsets)<br>

<b>/write.ps3/&lt;path>&b=</b>&lt;file2> - creates a text file with the data from file2<br>
<b>/write_ps3/&lt;path>&b=</b>&lt;file2> - adds data from file2 to file or create a new one<br>
<b>/write.ps3/&lt;path>&b=</b>&lt;file2><b>&line=</b>&lt;num> - overwrite specific line in a text file with data from file2<br>
<b>/write_ps3/&lt;path>&b=</b>&lt;file2><b>&line=</b>&lt;num> - insert data from file2 to text file in a line position<br>
<b>/write.ps3/&lt;path>&b=</b>&lt;file2><b>&find=</b>&lt;code> - insert data from file2 before &lt;code> if &lt;text> is not found<br>
<b>/write.ps3/&lt;path>&pos=</b>&lt;offset>&b=</b>&lt;file2> - patch a file with the data from file2<br>

<b>/dozip.ps3/&lt;folder-path></b> - creates a zip file of a folder<br>
<b>/dozip.ps3/&lt;folder-path>&to=&lt;folder-path></b> - creates a zip file of a folder in a specific path<br>
<b>/unzip.ps3/&lt;archive-file></b> - decompress a zip, rar, 7z, bz2, tar or tgz in the same folder<br>
<b>/unzip.ps3/&lt;archive-file>&to=&lt;folder-path></b> - decompress the archive in a specific path<br>
NOTE: These commands require PKGLAUNCH installed (version 20210217 or later) and /app_home/PS3_GAME<br>

<b>/mkdir.ps3</b> -  create default paths on /dev_hdd0 (GAMES, PS3ISO, packages, etc.)<br>
<b>/mkdir.ps3/&lt;path></b> - create a new folder<br>

<b>/rmdir.ps3</b> - clean history & delete default paths (empty folders)<br>
<b>/rmdir.ps3/&lt;path></b> - delete an empty folder<br>

<b>/dev_blind</b> - auto mount dev_blind<br>
<b>/dev_blind?</b> - show dev_blind status<br>
<b>/dev_blind?1</b> - force mount dev_blind<br>
<b>/dev_blind?0</b> - unmount dev_blind<br>

<b>/dev_hdd1</b> - auto mount dev_hdd1<br>

<b>/md5.ps3/&lt;path></b> - show MD5 of a file (useful to verify uploads)<br>

<b>/unlockhdd.ps3</b> - toggle reserved free space in HDD between 8% and 1% (Thanks to [USER=21]@3141card[/USER])<br>
<b>/unlockhdd.ps3?enable</b> - sets reserved HDD space to 1% (unlocks 7%)<br>
<b>/unlockhdd.ps3?disable</b> - restore the reserved HDD space to 8%<br>
<b>/unlockhdd.ps3?&lt;0-9>&opt=&lt;0/1></b> - sets % of minimum free space & HDD optimization status<br>

## In-game
<b>/videorec.ps3</b> - toggle video recording (in-game)<br>
<b>/videorec.ps3?&lt;params></b> - set video & audio formats: {mp4, jpeg, psp, hd, avc, aac, pcm, 64, 128, 384, 512, 768, 1024, 1536, 2048}<br>
<b>/videorec.ps3/&lt;path></b> - record the video to the specified file path on /dev_hdd0<br>
<b>/videorec.ps3?&lt;path>&video=&lt;format>&audio=&lt;format><br>

<b>/klic.ps3</b> - get klicensee of edats<br>
<b>/klic.ps3?auto</b> - turn on auto log on /dev_hdd0/klic.log<br>
<b>/klic.ps3?off</b> - turn off auto log<br>
<b>/klic.ps3?log</b> - toggle auto log<br>

<b>/secureid.ps3</b> - hook savedata_plugin to obtain secure id. Log to /dev_hdd0/secureid.log<br>

<b>/sysbgm.ps3</b> - toggle in-game background music playback (must be turned off before quit game)<br>
<b>/sysbgm.ps3?1</b> - enable in-game background music<br>
<b>/sysbgm.ps3?0</b> - disable in-game background music<br>
<b>/sysbgm.ps3?status</b> - show in-game background music status<br>

<b>/xmb.ps3$ingame_screenshot</b> - enable ingame screenshot (same as `R2`+`◯`)<br>

<b>/xmb.ps3$music</b> - macro to start play music on XMB<br>
<b>/xmb.ps3$video</b> - macro to start play video on XMB (All videos group must be selected)<br>
<b>/xmb.ps3$home</b> - go to webMAN Games entry on XMB (same as `L2`+`L3`+`R3`)<br>
<b>/xmb.ps3$home*</b> - go to webMAN Games + reload_category game<br>

## XMB
<details>
<summary>/install.ps3 - list of commands</summary>
<b>/install.ps3/&lt;pkg-path></b> - install a pkg stored in the path specified and delete the pkg after installation<br>
<b>/install_ps3/&lt;pkg-path></b> - install & keep the pkg<br>
<b>/install_ps3/&lt;folder-path></b> - install & keep all the pkg in the folder<br>
<b>/install.ps3/&lt;pkg-path>?</b> - Navigates to installation path if it already exists. Otherwise installs the pkg.<br>
<b>/xmb.ps3/install.ps3?url=&lt;url></b> - download, auto-install pkg and delete the pkg after installation<br>
<b>/xmb.ps3/install_ps3?url=&lt;url></b> - download, auto-install pkg and keep the pkg in /dev_hdd0/packages<br>

<b>/install.ps3/&lt;p3t-path></b> - install & keep the p3t theme (a copy will be created in `/dev_hdd0/theme`)<br>

<b>/install_ps3/&lt;pkg-path>?restart.ps3</b> - install & keep the pkg, then restart the console<br>
<b>/xmb.ps3/install.ps3?url=&lt;url>?restart.ps3</b> - download, auto-install pkg, delete the pkg, then restart the console<br>

<b>/install.ps3/&lt;folder-path></b> - Shows a GUI to select & install a pkg stored in the path specified<br>

<b>/install.ps3</b> - Shows a GUI to select & install a pkg stored in `/dev_hdd0/packages`<br>
<b>/install.ps3$</b> - Shows a GUI to select & install the addons stored in `/dev_hdd0/tmp/wm_res`<br>
<b>/install_ps3$all</b> - Install all pkg files in `/dev_hdd0/packages` & delete the pkg file<br>

<b>/install_ps3</b> - Shows a GUI & install all pkg files stored in `/dev_hdd0/packages`<br>
<b>/install_ps3$</b> - Shows a GUI & install all webman addons<br>
</details>

<b>/xmb.ps3/download.ps3?url=&lt;url></b> - download a file (e.g. a pkg) from the url to `/dev_hdd0/packages`<br>
<b>/xmb.ps3/download.ps3?to=&lt;path>&url=&lt;url></b> - download any file from the url to the path specified<br>

<b>/browser.ps3?&lt;url></b> - open url on PS3 web browser<br>
<b>/browser.ps3/&lt;path></b> - open local path on ps3 web browser (e.g. /browser.ps3/dev_hdd0)<br>
<b>/browser.ps3/&lt;cmd></b> - open web command on ps3 web browser (e.g. /browser.ps3/cpursx.ps3)<br>

<b>/silk.ps3?&lt;url></b> - open url on PS3 web browser (using Silk/Multimedia engine)<br>
<b>/webkit.ps3?&lt;url></b> - open url on PS3 web browser (using Webkit/Javascript engine)<br>

<b>/play.ps3&lt;script-file></b> - Execute script file. Must have .txt or .bat extension<br>
<b>/play.ps3?col=&lt;col-name>&seg=&lt;xmb-item-id></b> - Go to an XMB item and open it.<br>
```
col = game / video / friend / psn / network / music / photo / tv

NOTE: /xmb.ps3 is a new alias for /browser.ps3 since 1.47.34 (20210213)
```
<b>/xmb.ps3$&lt;cmd></b> - execute [explore_plugin XMB command](https://www.psdevwiki.com/ps3/Explore_plugin#Example_XMB_Commands:)<br>
<b>/xmb.ps3*&lt;cmd></b> - execute [xmb_plugin command](http://www.psdevwiki.com/ps3/Xmb_plugin#Function_23)<br>

<b>/xmb.ps3$vsh_menu</b> - Toggle VSH Menu<br>
<b>/xmb.ps3$slaunch</b> - Toggle sLaunch Menu<br>

<b>/xmb.ps3$screenshot/&lt;path+filename></b> - capture XMB screen and save it to the specified path<br>
<b>/xmb.ps3$screenshot?show</b> - shows the captured XMB screen<br>
<b>/xmb.ps3$screenshot?show?fast</b> - same as above, but image size is 25% smaller & lower quality<br>

## XMB Customization / Randomizers

<details>
<summary>Commands for coldboot, lines, wallpaper, theme, impose, psn_icons, earth, canyon</summary>
<b>/coldboot.ps3?&lt;#></b> - map /dev_hdd0/tmp/coldboot/&lt;#>.ac3 to coldboot sound in dev_flash<br>
<b>/coldboot.ps3?random</b> - set to use random coldboot sound (ac3)<br>
<b>/coldboot.ps3?disable</b> - disable remap & use coldboot_*.ac3 in /dev_flash<br>
<b>/coldboot.ps3</b> - show current setting or next random coldboot sound (ac3)<br>
<b>/coldboot.ps3?next</b> - set next id for coldboot sound (ac3)<br>
<b>/coldboot.ps3?prev</b> - set previous id for coldboot sound (ac3)<br>

<b>/lines.ps3?&lt;#></b> - map custom /dev_hdd0/tmp/lines/&lt;#>.qrc to lines.qrc in dev_flash<br>
<b>/lines.ps3?random</b> - set to use random lines qrc<br>
<b>/lines.ps3?disable</b> - disable remap & use default lines qrc in /dev_flash<br>
<b>/lines.ps3</b> - show current setting or next random lines.qrc<br>
<b>/lines.ps3?next</b> - set next id for lines.qrc<br>
<b>/lines.ps3?prev</b> - set previous id for lines.qrc<br>

<b>/theme.ps3?&lt;#></b> - install custom theme stored in /dev_hdd0/tmp/theme/&lt;#>.p3t<br>
<b>/theme.ps3?random</b> - set to install random theme on startup<br>
<b>/theme.ps3?disable</b> - disable installation of random theme on startup<br>
<b>/theme.ps3</b> - shows current setting or next random theme<br>
<b>/theme.ps3?next</b> - set next id for theme .p3t<br>
<b>/theme.ps3?prev</b> - set previous id for theme .p3t<br>

<b>/impose.ps3?&lt;#></b> - install custom theme stored in /dev_hdd0/tmp/impose/&lt;#>.rco<br>
<b>/impose.ps3?random</b> - set to install random impose page on startup<br>
<b>/impose.ps3?disable</b> - disable installation of random impose page on startup<br>
<b>/impose.ps3</b> - shows current setting or next random impose page<br>
<b>/impose.ps3?next</b> - set next id for impose page .rco<br>
<b>/impose.ps3?prev</b> - set previous id for impose page .rco<br>

<b>/wallpaper.ps3?&lt;#></b> - sets a specific wallpaper stored in /dev_hdd0/tmp/wallpaper/&lt;#>.png<br>
<b>/wallpaper.ps3?random</b> - sets a random wallpaper<br>
<b>/wallpaper.ps3?disable</b> - disable remap & use wallpaper in /dev_hdd0/home/**/theme/wallpaper.png<br>
<b>/wallpaper.ps3</b> - changes the current wallpaper, needs reload XMB or change XMB setting<br>
<b>/wallpaper.ps3?next</b> - set next id for wallpaper<br>
<b>/wallpaper.ps3?prev</b> - set previous id for wallpaper<br>

<b>/earth.ps3?&lt;#></b> - map custom /dev_hdd0/tmp/earth/&lt;#>.qrc to earth.qrc in dev_flash<br>
<b>/earth.ps3?random</b> - set to use random earth qrc<br>
<b>/earth.ps3?disable</b> - disable remap & use default earth.qrc in /dev_flash<br>
<b>/earth.ps3</b> - show current setting or next random earth qrc<br>
<b>/earth.ps3?next</b> - set next id for earth.qrc<br>
<b>/earth.ps3?prev</b> - set previous id for earth.qrc<br>

<b>/canyon.ps3?&lt;#></b> - map custom /dev_hdd0/tmp/canyon/&lt;#>.qrc to canyon.qrc in dev_flash<br>
<b>/canyon.ps3?random</b> - set to use map random canyon qrc<br>
<b>/canyon.ps3?disable</b> - disable remap & use default canyon.qrc in /dev_flash<br>
<b>/canyon.ps3</b> - show current setting or next random canyon qrc<br>
<b>/canyon.ps3?next</b> - set next id for canyon.qrc<br>
<b>/canyon.ps3?prev</b> - set previous id for canyon.qrc<br>

<b>/psn_icons.ps3?&lt;#></b> - map /dev_hdd0/tmp/psn_icons/&lt;#>/xmb_plugin_normal.rco & xmb_ingame.rco to /dev_flash<br>
<b>/psn_icons.ps3?random</b> - set to use random rco<br>
<b>/psn_icons.ps3?disable</b> - disable remap & use default rco in /dev_flash<br>
<b>/psn_icons.ps3</b> - show current setting or next random rco<br>
<b>/psn_icons.ps3?next</b> - set next id<br>
<b>/psn_icons.ps3?prev</b> - set previous id<br>

<b>/clock.ps3?&lt;#></b> - map custom /dev_hdd0/tmp/system_plugin/&lt;#>.rco to system_plugin.rco in dev_flash<br>
<b>/clock.ps3?random</b> - set to use random system_plugin.rco<br>
<b>/clock.ps3?disable</b> - disable remap & use default system_plugin.rco in /dev_flash<br>
<b>/clock.ps3</b> - show current setting or next random system_plugin.rco<br>
<b>/clock.ps3?next</b> - set next id<br>
<b>/clock.ps3?prev</b> - set previous id<br>

```
<#> can be a values between 1-254. If the file does not exist, the default file in /dev_flash is used.

TIP: Use L2+L3+R3 to set these visualizers or any movie as XMB background / dynamic theme.
```
</details>

* [Paths for XMB randomizer resources](https://github.com/aldostools/webMAN-MOD/wiki/webMAN-MOD-Customization#random-xmb-resources)
* [Link to packages with XMB randomizer resources](https://github.com/aldostools/Resources/releases/tag/XMB_Randomizers)

## Debug
<b>/home.ps3mapi</b> - ps3mapi home<br>
<b>/led.ps3mapi</b> - manage leds<br>
<b>/buzzer.ps3mapi</b> - ring the PS3 buzzer<br>
<b>/beep.ps3?&lt;#></b> - ring the PS3 buzzer (0-9)<br>

<b>/ps3mapi.ps3?&lt;PS3 MAPI COMMAND> - Executes a PS3MAPI server command and returns a JSON as response

<b>/mappath.ps3mapi</b> - redirect path (GUI for /remap.ps3)<br>

<b>/setmem.ps3mapi</b> - set value to process memory<br>
<b>/getmem.ps3mapi</b> - get value to process memory<br>

<b>/getmem.ps3mapi?proc=&lt;id></b> - view process<br>
<b>/getmem.ps3mapi?proc=&lt;id>&addr=</b>&lt;address><b>&len=</b>&lt;length><br>
<b>/getmem.ps3mapi?proc=&lt;id>&addr=</b>&lt;start-address><b>&len=</b>&lt;length><b>&dump=</b>&lt;size> - dump process<br>
<b>/getmem.ps3mapi?proc=&lt;id>&addr=</b>&lt;start-address><b>&find=</b>&lt;text> - search process (hex-code is used if first character is a digit)<br>
<b>/getmem.ps3mapi?proc=&lt;id>&addr=</b>&lt;start-address><b>&find=</b>&lt;mask> - use * as wildcard character<br>
Include &exact if searching text containing asterisks or use hex-code<br>
<b>/getmem.ps3mapi?proc=&lt;id>&addr=</b>&lt;start-address><b>&find=</b>&lt;hex-code><br>
<b>/getmem.ps3mapi?proc=&lt;id>&addr=</b>&lt;start-address><b>&step=</b>&lt;n><b>&find=</b>&lt;text><br>
include &stop=&lt;address> if need to search a specific memory range. The default search step is 4.<br>

<b>/setmem.ps3mapi?proc=&lt;id>&addr=&lt;patch-address>&val=&lt;hex-code></b> - patch process<br>
<ul><details><summary>Tips using /getmem.ps3, /setmem.ps3 & /patch.ps3</summary>
* TIP1: Use proc=1 for LV1, proc=2 for LV2 memory address, proc=3 for flash storage. If omitted it uses the current process id<br>
* TIP2: /patch.ps3 is an alias of <b>/setmem.ps3</b> or <b>/getmem.ps3</b><br>
* TIP3: Chain find= and val= to apply patches in variable memory locations. Wildcards are allowed in find.<br>
<br>
Example (patch explore_plugin.sprx of 4.86.1 Rebug Lite to view PNG and JPG in XMB File Explorer):<br>
<br>
<b>/patch.ps3?</b>addr=19A8000&stop=19D0000&find=fs_path&rep=2&offset=16&val=2E4A5047000000002E706E67000000002E676966000000002E626D70000000002E67696D000000002E504E4700
</details></ul>

<b>/vshplugin.ps3mapi</b> - list, load & unload vsh plugins from memory<br>
<b>/vshplugin.ps3mapi?s=0</b> - save currently loaded vsh plugins to boot_plugins.txt<br>
*0=boot_plugins.txt, 1=mamba_plugins.txt, 2=prx_plugins.txt, 3=plugins.txt<br>

<b>/kernelplugin.ps3mapi</b> - list, load & unload vsh plugins from memory<br>
<b>/kernelplugin.ps3mapi?s=0</b> - save currently loaded kernel plugins to boot_plugins_kernel.txt<br>
*0=boot_plugins_kernel.txt, 1=boot_plugins_kernel_nocobra.txt or boot_plugins_kernel_nocobra_dex.txt<br>

<b>/gameplugin.ps3mapi</b> - list, load & unload in-game plugins from memory<br>

<b>/loadprx.ps3/&lt;path></b> - load prx in slot 6. Unloads the VSH plugin if it's already loaded.<br>
<b>/loadprx.ps3?slot=&lt;n>&prx=&lt;path></b> - load sprx in the specifed slot (default slot 6)<br>

<b>/loadprx_ps3/&lt;path></b> - load prx in slot 6. Ignores the command if the VSH plugin is already loaded.<br>
<b>/loadprx_ps3?slot=&lt;n>&prx=&lt;path></b> -load sprx in the specifed slot. Ignores the command if the VSH plugin is already loaded.<br>

<b>/unloadprx.ps3?slot=&lt;n></b> - unload prx from slot number<br>
<b>/unloadprx.ps3?prx=&lt;name></b> - unload prx by process name<br>
<b>/unloadprx.ps3/&lt;path></b> - unload prx by path<br>
<b>/unloadprx.ps3?id=&lt;plugin-id></b> - unload a system xmb plugin by id number<br>

<b>/xmb.ps3$rsx_pause</b> - pause rsx processor (pause system)<br>
<b>/xmb.ps3$rsx_continue</b> - continue rsx processor<br>

<b>/xmb.ps3$xregistry(&lt;id>) show</b> - value by id from xregistry.sys<br>
<b>/xmb.ps3$xregistry(&lt;id>)=&lt;value></b> - update value by id in xregistry.sys<br>
<b>/xmb.ps3$xregistry(&lt;key path>) show</b> - value by key path in xregistry.sys<br>
<b>/xmb.ps3$xregistry(&lt;key path>)=&lt;value></b> - update value by key path in xregistry.sys<br>

<details>
<summary>LV1 & LV2 peek, poke, find commands</summary>
<b>/peek.lv2?&lt;address></b> - peek lv2 memory address<br>
<b>/poke.lv2?&lt;address>=&lt;hex or text value></b> - poke value into lv2 memory address<br>
<b>/poke.lv2?&lt;address>&=&lt;hex value></b> - apply 'and' value into lv2 memory address<br>
<b>/poke.lv2?&lt;address>|=&lt;hex value></b> - apply 'or' value into lv2 memory address<br>
<b>/poke.lv2?&lt;address>^=&lt;hex value></b> - apply 'xor' value into lv2 memory address<br>
<b>/poke.lv2?&lt;address>+=&lt;hex value></b> - add value to 64bit value in lv2 memory address<br>
<b>/poke.lv2?&lt;address>-=&lt;hex value></b> - substract value from 64bit value in lv2 memory address<br>
<b>/poke.lv2?&lt;address>@=&lt;max value></b> - add 1 to 64bit value in lv2 memory address. reset to 0 if exceed max value<br>

<b>/find.lv2?&lt;start-address>=&lt;hex or text value-to-find></b> - find a value in lv2 memory starting from an address<br>
<b>/find.lv2?&lt;start-address>=&lt;hex or text value-to-find>!</b> - find a value in aligned lv2 memory starting from an address (4X faster)<br>

<b>/find.lv2?&lt;start-address>=&lt;hex or text value-to-find>&align<br>
<b>/find.lv2?&lt;start-address>=&lt;hex or text value-to-find>&stop=&lt;stop-address><br>
<b>/find.lv2?&lt;start-address>=&lt;hex or text value-to-find>&rep=&lt;times><br>
<b>/find.lv2?&lt;start-address>=&lt;hex or text value-to-find>&align&stop=&lt;stop-address>&rep=&lt;times><br>
```
NOTE: The search value supports wild card bytes in hex or text formats. e.g. P**_GAME or 0x11**33****66
```
<b>/peek.lv1?&lt;address></b> - peek lv1 memory address<br>
<b>/poke.lv1?&lt;address>=&lt;hex or text value></b> - poke value into lv1 memory address<br>
<b>/poke.lv1?&lt;address>&=&lt;hex value></b> - apply 'and' value into lv1 memory address<br>
<b>/poke.lv1?&lt;address>|=&lt;hex value></b> - apply 'or' value into lv1 memory address<br>
<b>/poke.lv1?&lt;address>^=&lt;hex value></b> - apply 'xor' value into lv1 memory address<br>
<b>/poke.lv1?&lt;address>+=&lt;hex value></b> - add value to 64bit value in lv1 memory address<br>
<b>/poke.lv1?&lt;address>-=&lt;hex value></b> - substract value from 64bit value in lv1 memory address<br>
<b>/poke.lv1?&lt;address>@=&lt;max value></b> - add 1 to 64bit value in lv1 memory address. reset to 0 if exceed max value<br>

<b>/find.lv1?&lt;start-address>=&lt;hex or text value-to-find></b> - find a value in lv1 memory starting from an address<br>
<b>/find.lv1?&lt;start-address>=&lt;hex or text value-to-find>!</b> - find a value in aligned lv1 memory starting from an address (4X faster)<br>

<b>/find.lv1?&lt;start-address>=&lt;hex or text value-to-find>&align<br>
<b>/find.lv1?&lt;start-address>=&lt;hex or text value-to-find>&stop=&lt;stop-address><br>
<b>/find.lv1?&lt;start-address>=&lt;hex or text value-to-find>&rep=&lt;times><br>
<b>/find.lv1?&lt;start-address>=&lt;hex or text value-to-find>&align&stop=&lt;stop-address>&rep=&lt;times><br>
</details>

<b>/dump.ps3?lv1</b> - dump lv1 memory (16MB)<br>
<b>/dump.ps3?lv2</b> - dump lv2 memory (8MB)<br>
<b>/dump.ps3?full</b> - dump full memory (256MB)<br>
<b>/dump.ps3?rsx</b> - dump rsx memory (256MB)<br>
<b>/dump.ps3?&lt;start-address>&size=&lt;n></b> - dump n megabytes from the specified memory address<br>
<b>/dump.ps3?flash</b> - dump [NOR flash storage](https://www.psdevwiki.com/ps3/Flash) (16MB)<br>
<b>/dump.ps3?flash&size=256</b> - dump [NAND flash storage](https://www.psdevwiki.com/ps3/Flash) (256MB)<br>
<b>/dump.ps3?flash&size=225&start=15</b> - dump eFlash area (225MB)<br>

<b>/nobd.ps3</b> - Toggle noBD<br>
<b>/nobd.ps3?</b> - Show status noBD<br>
<b>/nobd.ps3?enable</b> - Patch noBD<br>
<b>/nobd.ps3?disable</b> - Restore normal BD<br>

## Notifications & system info
<b>/popup.ps3</b> - display systeminfo. ( same as `SELECT` + `START` )<br>
<b>/popup.ps3/&lt;text></b> - display popup message<br>
<b>/popup.ps3$&lt;text></b> - display persistent popup message<br>
<b>/popup.ps3?&lt;msg>&snd=&lt;id></b> - show message with play sound alert (id=0-9)<br>
<b>/popup.ps3?&lt;msg>&icon=&lt;id></b> - show message with RCO icon (id=0-50)<br>
<b>/popup.ps3?&lt;msg>&icon=&lt;0-50>&snd=&lt;0-9></b> - show message with RCO icon & sound<br>
<b>/popup.ps3?&lt;msg>&icon=&lt;rsc_icon></b> (e.g. /popup.ps3?Hello&icon=item_tex_cam_facebook)<br>
<b>/popup.ps3?&lt;msg>&icon=&lt;rsc_icon>&rco=&lt;plugin_name></b> (e.g. /popup.ps3?Hello&icon=item_tex_NewAvc&rco=explore_plugin)<br>
<b>/popup.ps3*&lt;text></b> - display popup message at the bottom of the screen<br>
Button icons: ~0 = Circle, ~1 = Cross, ~2 = Square, ~3 = Triangle, ~> = Select, ~? = Start, ~: = L3, ~= = R3, ~B = PS<br>
<b>/popup.ps3=&lt;text></b> - Returns text in raw mode (e.g. /popup.ps3=&lt;H1 style=color:red>Hello)<br>
<b>/popup.ps3?&lt;rsc_msg>&rco=&lt;plugin_name></b> - Show text from RCO<br>
<b>/popup.ps3?&lt;rsc_msg>&rco=&lt;plugin_name>&icon=&lt;id></b> - Show text + icon from RCO<br>

<b>/popup.ps3$</b> - show persistent info ON<br>
<b>/popup.ps3*</b> - turn off persistent notification<br>
<b>/popup.ps3?</b> - show webman version<br>

<b>/popup.ps3?&lt;url> show message from a remote http server text file
e.g. Latest version is x.xx&icon=38&snd=5

<b>/popup.ps3@&lt;text></b> - display a message using VshFpsCounter plugin<br>
This command refreshes the text persistently every 3 seconds. Use the `@info` tag to monitor system information.<br>
<ul>
<details>
<summary>List of available <b>@info</b> tags</summary>
<table>
<tr><th>Tag name<th>Description</th></tr>
<tr><td>@info<td>display free disk space on /dev_hdd0</tr>
<tr><td>@info1<td>display free disk space on /dev_usb000</tr>
<tr><td>@info2<td>display free disk space on /dev_usb001</tr>
<tr><td>@info3<td>display free disk space on /dev_usb002</tr>
<tr><td>@info4<td>display free disk space on /dev_usb003</tr>
<tr><td>@info5<td>display free disk space on /dev_ntfs0:</tr>
<tr><td>@info6<td>Free memory</tr>
<tr><td>@info7<td>Memory usage</tr>
<tr><td>@info8<td>Syscall status</tr>
<tr><td>@info9<td>CPU & RSX Temperature information + % fan speed</tr>
<tr><td>@info10<td>Fan Mode</tr>
<tr><td>@info11<td>Startup time</tr>
<tr><td>@info12<td>Play time</tr>
<tr><td>@info13<td>Runtime time + total boot cycles</tr>
<tr><td>@info14<td>Current date & time</tr>
<tr><td>@info15<td>Game ID + Title (ingame only)</tr>
<tr><td>@info16<td>Process ID</tr>
<tr><td>@info17<td>PSID</tr>
<tr><td>@info18<td>IDPS LV2</tr>
<tr><td>@info19<td>IDPS EID0</tr>
<tr><td>@info20<td>Firmware Version + Payload</tr>
<tr><td>@info21<td>Mac Address</tr>
<tr><td>@info22<td>IP Address</tr>
<tr><td>@info23<td>User home directory</tr>
<tr><td>@info24<td>Current version of webMAN MOD</tr>
<tr><td>@info25<td>Blu-ray drive vendor and product identification</tr>
<tr><td>@info26<td>GPU Core Clock speed</tr>
<tr><td>@info27<td>GPU VRAM Clock 1 speed</tr>
<tr><td>@info27<td>GPU VRAM Clock 2 speed</tr>
</table>

Tags with ids from 100-125 returns the same information without a label prefix<br>
</details>
</ul>
<b>/notify.ps3mapi</b> - show an on-screen notification<br>
<br>
<b>/bdinfo.ps3</b> - Display blu-ray drive vendor and product identification<br>
<b>/bdinfo.ps3/&lt;file-path></b> - Dump blu-ray drive vendor and product identification to file<br>
<b>/bdinfo.ps3?0x&lt;device-id></b> - Send SCSI command INQUIRY to specific SCSI device<br>
<br>
<b>/chat.ps3</b> - chat in local network (this feature is not longer available on distributed binaries)<br>
<br>
<b>/qr.ps3&lt;text></b> - Display text or URL as QR code (available since 1.47.47e)

## Gamepad Emulation
<b>/pad.ps3?&lt;buttons></b> - press buttons on the virtual pad<br>
<b>/pad.ps3?off</b> - turns off virtual pad<br>
<b>/pad.ps3?hold&lt;buttons></b> - keeps the specified buttons pressed<br>
<b>/pad.ps3?release</b> - release all the buttons<br>
<b>/pad.ps3?accept</b> - press `✖` or `◯` on asian consoles<br>
<b>/pad.ps3?cancel</b> - press `◯` or `✖` on asian consoles<br>

Example: `/pad.ps3?down_l1_l2_r1_r2_l3_hold`  &lt;= Use this QA combo on Network Setting<br>

<b>/pad.ps3?cross=enter</b> - Sets `✖` as enter, `◯` as cancel  (PS3 is rebooted)<br>
<b>/pad.ps3?cross=swap</b> - Swaps the behavior of `✖` and `◯` (PS3 is rebooted)<br>
<b>/pad.ps3?circle=enter</b> - Sets `◯` as enter, `✖` as cancel  (PS3 is rebooted)<br>
<b>/pad.ps3?circle=swap</b> - Swaps the behavior of `✖` and `◯` (PS3 is rebooted)<br>

Since 1.47.46f wait & multi-pad commands are supported by a single call to /pad.ps3. For wait use: `|<seconds>|`

Example: `/pad.ps3?cross|1|cross|5|circle` <= press `✖`, waits 1 second, press`✖` again, waits 5 seconds, press `◯`

<b>/combo.ps3?&lt;button></b> - simulate press buttons without produce the pad event (used to call combos)<br>
```
button names:
up, down, left, right, cross, circle, square, triangle, r1, r2, l1, l2, psbtn, select, start, hold, release
analogL_up, analogL_down, analogL_left, analogL_right
analogR_up, analogR_down, analogR_left, analogR_right
```

<b>/combos.html</b> - Web GUI to select and edit custom combo scripts<br>

## Togglers
<b>/xmb.ps3$toggle_rebug_mode</b> - select REBUG Mode Debug XMB<br>
<b>/xmb.ps3$toggle_normal_mode</b> - select Normal Mode (CEX vsh.self)<br>
<b>/xmb.ps3$toggle_debug_menu</b> - toggle between DEX Debug Menu and CEX QA Menu (sysconf_plugin.sprx)<br>

<b>/xmb.ps3$toggle_cobra</b> - toggle cobra stage2 in dev_flash (webMAN is not loaded on startup)<br>
<b>/xmb.ps3$toggle_ps2emu</b> - swap ps2emus in dev_flash<br>

<b>/xmb.ps3$ps2_netemu</b> - sets ps2_netemu as default ps2 emulator in CECH-A,B,C,D consoles (phat)<br>
<b>/xmb.ps3$ps2emu</b> - restores the default ps2 emulator in CECH-A,B,C,D consoles (phat)<br>

<b>/xmb.ps3$enable_classic_ps2_mode</b> - enable ps2 classic flag (old Rebug only)<br>
<b>/xmb.ps3$disable_classic_ps2_mode</b> - disable ps2 classic flag<br>

## Misc
<b>/admin.ps3?</b> - show 'admin mode' status<br>
<b>/admin.ps3?disabled</b> - switches to 'user mode' (blocks ftp server and some functions are limited)<br>
<b>/admin.ps3?enabled&pwd=&lt;password></b> - switches to 'admin mode' (if password is correct)<br>

<b>/wait.ps3?&lt;secs></b> - wait n seconds. Can be used in a multi-commands request.<br>
<b>/wait.ps3/&lt;path></b> - wait for a path or file. Maximum wait is 60 seconds.<br>
<b>/wait.ps3?xmb</b> - wait for XMB. Maximum wait is 30 seconds.<br>

<b>/cpursx_ps3</b> - show cpu/rsx temperature only<br>

<b>/minver.ps3</b> - show minimum firmware version you can downgrade<br>

<b>/rebuild.ps3</b> - rebuild database<br>
<b>/recovery.ps3</b> - enter into pseudo recovery mode (only works on NOR-FLASH PS3 consoles)<br>

# PS3MAPI server commands

PS3MAPI server is a real time modding (RTM) and basic debugging tool that lets access memory and control processes from another device.
It can run on HEN or CFW offering similar features to other APIs and additional functions. However its performance is not the best compared to CCAPI or TMAPI.

> [!NOTE]
> Enable PS3MAPI server in `XMB/In-Game PAD Shortcuts` settings of [/setup.ps3](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#xmbin-game-pad-shortcuts)
![image](https://github.com/user-attachments/assets/6b99cb54-f012-459d-91e0-cfc5d19acd03)

webMAN MOD 1.47.48c introduced the web command `/ps3mapi.ps3?<PS3 MAPI COMMAND>` which performs PS3MAPI command through HTTP protocol and returns the response as JSON.
````Python
## Supported PS3MAPI Server but NOT by /ps3mapi.ps3 ##
/<web command>
GET /<web command>
DISCONNECT
TYPE <A/I>
PASV

## Supported by PS3MAPI Server and /ps3mapi.ps3 ##
CORE GETVERSION
SERVER GETVERSION
CORE GETMINVERSION
SERVER GETMINVERSION
PS3 REBOOT
PS3 SOFTREBOOT
PS3 HARDREBOOT
PS3 SHUTDOWN
PS3 GETFWVERSION
PS3 GETFWMINVERSION
PS3 GETFWTYPE
PS3 GETSYSINFO <id>
PS3 GETBDINFO <dump-file>
PS3 GETNOBDINFO
PS3 GETCLOCKINFO
PS3 NOTIFY <msg>&icon=<0-50>&snd=<0-9>
PS3 BUZZER<0-9>
PS3 LED <color> <mode>
PS3 GETTEMP
PS3 DISABLESYSCALL <sc-num>
PS3 CHECKSYSCALL <sc-num>
PS3 PDISABLESYSCALL8 <mode>
PS3 PCHECKSYSCALL8
PS3 DELHISTORY
PS3 DELHISTORY+F
PS3 REMOVEHOOK
PS3 GETRSXCLOCK
PS3 SETGPUCLOCK <mhz>
PS3 SETVRAMCLOCK <mhz>
PS3 SETVRAMCLOCK2 <mhz>
PS3 GETIDPS
PS3 SETIDPS <part1> <part2>
PS3 GETPSID
PS3 SETPSID <part1> <part2>
PROCESS GETNAME <pid>
PROCESS GETALLPID
PROCESS GETCURRENTPID
MEMORY GET <pid> <offset> <size> <= Memory data is sent through data port
MEMORY SET <pid> <offset>        <= New data is received through data port
MEMORY PAYLOAD <pid> <payload-path>
MEMORY PAYLOAD <pid> unload
MEMORY PAGEALLOCATE <pid> <size> <page_size> <flags> <is_executable>
MEMORY PAGEFREE <pid> <flags> <page_table_0> <page_table_1>
MODULE GETNAME <pid> <prxid>
MODULE GETFILENAME <pid> <prxid>
MODULE UNLOAD <pid> <prx-id>
MODULE LOAD <pid> <prx_path>
MODULE LOADVSHPLUGS <slot> <prx-path>
MODULE UNLOADVSHPLUGS <slot>
MODULE GETVSHPLUGINFO <slot>
MODULE GETSEGMENTS <pid> <prx-id>
THREAD CREATE <pid> <page_table_0> <toc> <arg> <prio> <stack_size> <name>
REGISTRY GET <regkey>
REGISTRY SET <regkey> <value>
PEEKLV1 <address>
PEEKLV2 <address>
POKELV1 <address> <value>
POKELV2 <address> <value>
SYSCALL <syscall-number>|0x<hex-value>|<decimal-value>|<string-value>
FILE EXISTS <file-path>
FILE ISDIR <file-path>
FILE SIZE <file-path>
FILE MD5 <file-path>
````