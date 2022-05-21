# Introduction

webMAN MOD includes a set of debugging tools that help to automate and modify processes running in memory of the PS3. 

Among the tools included are:
* Dumpers for LV1 memory, LV2 memory & storage devices (flash, internal hdd & usb devices)
  * /dump.ps3&lt;lv1/lv2/full/flash/vsh/rsx>
* File viewers & editors in hex mode, PARAM.SFO, text editor
  * /hexview.ps3&lt;file>
  * /view.ps3&lt;sfo-file>
  * /edit.ps3&lt;txt-file>
* Remote pkg installer & file downloaders
  * /install.ps3&lt;pkg-file>
  * /download.ps3&lt;url-file>
  * &lt;path-to-local-file>
* Memory viewer & finder
  * /peek.lv1, /poke.lv1 & /find.lv1
  * /peek.lv2, /poke.lv2 & /find.lv2
* PS3MAPI web interface & commands
  * /home.ps3mapi
  * /mappath.ps3mapi
  * /getmem.ps3mapi, /setmem.ps3mapi, /patch.ps3mpi
  * /vshplugin.ps3mapi, /kernelplugin.ps3mapi, /gameplugin.ps3mapi
  * /setidps.ps3mapi, /consoleid.ps3, /idps.ps3, psid.ps3
  * /syscall.ps3mapi, /syscall8.ps3mapi, /syscall.ps3
  * /notify.ps3mapi, /popup.ps3, /led.ps3, /buzzer.ps3mapi, /beep.ps3
* Artemis patch engine
  * /artemis.ps3

# Artermis

Since build 1.47.41, the full edition includes a modified version of Artemis patch engine based on [bucanero's fork]
(https://github.com/bucanero/ArtemisPS3).