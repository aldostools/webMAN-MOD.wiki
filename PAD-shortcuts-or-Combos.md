<table>
<tr>
<td><img src="https://github.com/aldostools/webMAN-MOD/assets/974897/082c3060-3301-4999-bd6a-1d8d1c42f0ef">
<td width=30%>💡 Print this cheat sheet and<br>place it near the PS3 console<p>You can find it in <a href="https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#xmbin-game-pad-shortcuts">/setup.ps3</a><p><p><p>✅ = Combos used often
</table>

<H2>General Combos</H2>

<b>`SELECT` + `START`</b> = System information: Temperature, FW version, Payload, IP, Free HDD, Free RAM<br>
&gt;&gt; _Press the buttons for few seconds to enable/disable persistent popup. You will hear 1 or 2 beeps._

<b>`R2` + `◯`</b> = Show GPU Core/VRAM Clock Speed + Game ID + version / Cancel copy / cancel fix game<br>

```
It also shows idps/idps + enable in-game screenshot on CFW + backup/restore act.dat on HEN
If game is PS1/PS2 /dev_bdvd/SYSTEM.CNF is displayed as notification
If /dev_bdvd is not mounted, the game in /app_home is displayed.
```

<b>`L2` + `START`</b> = Play Disc (Launches the mounted game from XMB)<br>
<b>`R2` + `START`</b> = Play /app_home/PS3_GAME/ (Launches apps or the mounted game from XMB)<br>

<b>`SELECT` + `R2` + `◯`</b> = Quick install the next pkg file in /dev_hdd0/packages (install from XMB)<br>


<H2>Scan for Content</H2>

<b>`SELECT` + `L3`</b> = Refresh XML with no extended content profile (0)<br>

<b>`SELECT` + `L3` + `L1` + `R1`</b> = Refresh XML + Reload XMB (if the app is installed)<br>

Hold <b>`L2` + `R2`</b> when system starts to prevent content scanning on startup<br>
&gt;&gt; _The combo also prevents auto-mount last game on startup (if the option is enabled)_

<b>`L3` + `R3`</b> = Toggle FPS / Scan / Copy progress messages<br>

<h3>Extended Content Profile</h3>
List Games for Extended Content Profile &lt;n> = 0, 1, 2, 3, 4, 5:<br>

<b>`SELECT` + `L3` + `R2`</b> = Refresh XML + profile1 (normal folders + /GAMES_1, /PS3ISO_1, etc.)<br>
<b>`SELECT` + `L3` + `L2`</b> = Refresh XML + profile2 (normal folders + /GAMES_2, /PS3ISO_2, etc.)<br>
<b>`SELECT` + `L3` + `R1`</b> = Refresh XML + profile3 (normal folders + /GAMES_3, /PS3ISO_3, etc.)<br>
<b>`SELECT` + `L3` + `L1`</b> = Refresh XML + profile4 (normal folders + /GAMES_4, /PS3ISO_4, etc.)<br>

Note: If webMAN Games menu was accessed, you'll need to restart the console or reload XMB to see the changes.<br>

The Extended Content Profile 5 shows the content of all the profiles. There is not a combo for it. Use [`/setup.ps3`](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options)
<hr>

<b>`L2` + `L3` + `R3`</b> = Go to webMAN Games entry on XMB<br>
```
TIP: Use L2 + L3 + R3 to set the audio visualization, video player or photo slider as XMB background
or "dynamic theme'. If the XMB navigation gets stuck, press L2 + L3 + R3 again to fix the issue. 
Works great with Gaia and Canyon mods by @DeViL303

TIP2: Copy the custom Gaia visualizations to /dev_hdd0/tmp/earth/<#>.qrc (e.g. 1.qrc, 2.qrc, etc.) auto change on every boot.
```

<b>`L2` + `R2` + `L3` + `R3`</b> = Same as above, but also reloads Game column
```
TIP: Use this combo to navigate XMB while downloading or installing a PKG file

TIP2: To make a video play in background, press the combo immediately after load
the video from XMB (while the video is still loading and showing a black screen).
Pressing the combo after the video is loaded, the XMB will be displayed with the video paused.
```

<H2>Temperature</H2>

<b>`SELECT` + `START`</b> = Shows System info. Shows almost the same info as /cpursx.ps3<br>

<b>`SELECT` + `START` + `R2`</b> = Shows in-game info (game name / play time) or fix/copy progress<br>

<b>`L3` + `R2` + `START`</b> = Toggle fan control on/off (SYSCON mode/dynamic mode)<br>
<b>`L3` + `L2` + `START`</b> = Set fan control mode to auto #2<br>
<b>`L3` + `L2` + `R2` + `START`</b> = Set fan control mode to PS2 manual mode<br>

<b>`SELECT` + `RIGHT`</b> = Increase maximum temperature (switch to dynamic fan mode)<br>
<b>`SELECT` + `LEFT`</b> = Decrease maximum temperature (switch to dynamic fan mode)<br>

<b>`SELECT` + `UP`</b> = Increase fan speed (switch to manual fan mode)<br>
<b>`SELECT` + `DOWN`</b> = Decrease fan speed (switch to manual fan mode)<br>

<H2>RSX Overclocking</H2>

<b>`SELECT` + `L2` + `RIGHT`</b> = Increase GPU VRAM clock speed +25 Mhz<br>
<b>`SELECT` + `L2` + `LEFT`</b> = Decrease GPU VRAM clock speed -25 Mhz<br>

<b>`SELECT` + `L2` + `UP`</b> = Increase GPU Core clock speed +50 Mhz<br>
<b>`SELECT` + `L2` + `DOWN`</b> = Decrease GPU Core clock speed +50 Mhz<br>

<b>`SELECT` + `◯`</b> = Restore RSX clock frequencies to the default values configured for XMB in [/setup.ps3](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#overclocking-settings)

Hold `L2` or `R2` to skip auto-overclocking during system startup.

<H2>Mount</H2>

Hold <b>` ✖ `</b> when a game is mounting to force auto-play (if Auto-Play setting is disabled)<BR>
Hold <b>`◯`</b> when a game is mounting to cancel auto-play (if Auto-Play setting is enabled)

Hold <b>`L2`</b> button to cancel auto-play of the mounted game.

Hold <b>`R2`</b> when a game is mounting to use ps1_netemu / ps2_netemu / disable syscalls on PS3<br>
Hold <b>`L2`</b> when a game is mounting to use ps1_emu / ps2_emu<br>
Hold <b>`R1`</b> when a game is mounting to toggle emu / netemu

<b>`SELECT` + `▢`</b> = Toggle External Game Data<br>

<b>`SELECT` + `R1`</b> = Mount next game in Last Game list<br>

<b>`SELECT` + `L1`</b> = Mount previous game in Last Game list<br>

<b>`SELECT` + `R2` + `▢`</b> = Mount root of `/net0` as `/dev_bdvd`<br>

<b>`SELECT` + `L2` + `▢`</b> = Mount root of `/net1` as `/dev_bdvd`<br>


<H2>Unmount</H2>

<b>`SELECT` + `◯`</b> = Unmount the currently mounted ISO or folder<br>
```
When SELECT + ◯ is used to unmount the current game, the folder /dev_hdd0/packages is automatically mapped to /app_home.
This allows you to ★ Install All Package Files found that folder using △ on Package Manager > Standard Location

Since wMM 1.47.25.2 several combos that use ◯ now use (X) on Japanese consoles. e.g. SELECT + (X)
```

Hold <b>`L2` + `R2`</b> when system starts to prevent auto-mount last game on startup (if the option is enabled)

<H2>PS3 Browser</H2>

<b>`L2` + `R2` + `◯`</b> = Open File Manager<br>


<b>`L2` + `R2` + `R1` + `◯`</b> = Open Games List `/index.ps3`<br>

<b>`L2` + `R2` + `L1` + `◯`</b> = Open System Info `/cpursx.ps3`<br>

<b>`L2` + `R2` + `L1` + `R1` + `◯`</b> = Open Setup [`/setup.ps3`](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options)<br>


<H2>Quit & Restart</H2>

<b>`L3` + `R2` + `◯`</b> = Restart console<br>
<b>`L3` + `R1` + `◯`</b> = Restart console (vsh restart)<br>

<b>`L3` + `R2` + ` ✖ `</b> = Shutdown console<br>
<b>`L3` + `R1` + ` ✖ `</b> = Shutdown console (turn off using vsh call)<br>


<b>`R2` + `L3` + `R3`</b> = Unloads webMAN MOD (sets fan to PS2 mode if dynamic fan mode is selected)<br>
<ul><details>
<summary>How to force unload wMM from memory to free resources</summary>
Create <b>/dev_hdd0/tmp/wm_unload</b> to force unload wMM from memory.<br>
It causes a LV2 kernel interrupt(exception) that may freeze some consoles.
</details></ul>

<b>`SELECT` + `L3` + `L2` + `R2`</b> = FAIL SAFE (deletes `/dev_hdd0/boot_plugins.txt` & reboot)<br>

<b>`SELECT` + `R3` + `L2` + `R2`</b> = Reset SAFE (deletes webMAN MOD config file & reboot)<br>


<H2>Stealth</H2>

<b>`R2` + `△`</b> = Disable CFW syscalls. It also enables the screen Sign In To PSN on Network column<br>

<b>`R2` + `◯`</b> = Show Name + Title ID / SYSTEM.CNF / Cancel copy / cancel fix game / show idps/psid + enable in-game screenshot<br>

<b>`R2` + `▢`</b> = Performs custom combo (default: Block online servers)<br>


<b>`L3` + `R3` + `R2`</b> = Unloads webMAN MOD (this combo is used also by PSN patch to enable PSN access)<br>

Hold <b>`R2`</b> button to disable CFW syscalls when a PS3 game is being mounted.<br>
If the game path includes the tag `[online]` the CFW syscalls are auto-disabled except if `R2` is pressed.


<H2>Video Rec & Screenshot</H2>

<b>`SELECT` + `R3`</b> = Toggle in-game video recorder<br>

<b>`SELECT` + `R3` + `L2`</b> = Select video rec setting<br>

<b>`SELECT` + `R3` + `R2`</b> = Change value of the selected video rec setting<br>

<b>`SELECT` + `R3`+ `R2` + `L2`</b> = Load video_rec.sprx and unload webMAN MOD to free more memory
```
The combos in video_rec.sprx are:
R3 = record video using bg memory container
R2 + R3 / L2 + R3 = record video using app memory container
L2 + R2+L3 = default format
R2 + L3 = change audio format
L2 + L3 = change video format
R3 + L3 = Unload video_rec.sprx
```

<b>`L2` + `R2` + `SELECT` + `START`</b> = Capture XMB screenshot (full edition only)<br>
<br>
NOTE: For in-game screenshots use the XMB option Save Screenshot under Photo column.<br>
TIP: Some games allows capture using `PS` + `START` or press PrintScreen key on USB keyboard.

<H2>Togglers</H2>

<b>`L1` + `R1` + `△`</b> = Toggle between Full/Standard and Lite editions<br>

<b>`SELECT` + `L2` + `R2`</b> = Switch PS2EMU<br>

<b>`SELECT` + `L2` + `△`</b> = Toggle PS2CLASSIC flag file<br>


<b>`L3` + `L2` + `△`</b> = Toggle COBRA (webMAN will not load when system starts when Cobra is disabled)<br>

<b>`L3` + `L2` + `▢`</b> = REBUG Mode Switcher (toggles VSH to Rebug mode)<br>

<b>`L3` + `L2` + `◯`</b> = Normal Mode Switcher (toggles VSH to Normal mode)<br>

<b>`L3` + `L2` + ` ✖ `</b> = DEBUG Menu Switcher (toggle `sysconf_plugin.sprx` between CEX/DEX)<br>


<H2>Custom</H2>

<b>`R2` + `▢`</b> = Performs custom combo (default: Block online servers)<br>

Use `/combos.html` to select and edit the custom combo files using a slider GUI.

Since 1.47.37 the combo files can be a single line web command or a multi-line webMAN script.

Supported custom combo file names:<br>
```
/dev_hdd0/tmp/wm_combo/wm_custom_r2_square
/dev_hdd0/tmp/wm_combo/wm_custom_r2_triangle
/dev_hdd0/tmp/wm_combo/wm_custom_r2_circle

/dev_hdd0/tmp/wm_combo/wm_custom_l3_r3
/dev_hdd0/tmp/wm_combo/wm_custom_l3_r3_l2
/dev_hdd0/tmp/wm_combo/wm_custom_l3_r3_l2_r2

/dev_hdd0/tmp/wm_combo/wm_custom_l1_r1_triangle

/dev_hdd0/tmp/wm_combo/wm_custom_select_square
/dev_hdd0/tmp/wm_combo/wm_custom_select_circle
/dev_hdd0/tmp/wm_combo/wm_custom_select_triangle
/dev_hdd0/tmp/wm_combo/wm_custom_select_cross
/dev_hdd0/tmp/wm_combo/wm_custom_select_up
/dev_hdd0/tmp/wm_combo/wm_custom_select_down
/dev_hdd0/tmp/wm_combo/wm_custom_select_left
/dev_hdd0/tmp/wm_combo/wm_custom_select_right
/dev_hdd0/tmp/wm_combo/wm_custom_select_l1
/dev_hdd0/tmp/wm_combo/wm_custom_select_r1
/dev_hdd0/tmp/wm_combo/wm_custom_select_r2_circle

/dev_hdd0/tmp/wm_combo/wm_custom_l2_r2
/dev_hdd0/tmp/wm_combo/wm_custom_l2_r2_circle
/dev_hdd0/tmp/wm_combo/wm_custom_l2_r2_r1_circle
/dev_hdd0/tmp/wm_combo/wm_custom_l2_r2_l1_circle
/dev_hdd0/tmp/wm_combo/wm_custom_l2_r2_l1_r1_circle

/dev_hdd0/tmp/wm_custom_combo (this is the old file name - instead use wm_custom_r2_square)
```