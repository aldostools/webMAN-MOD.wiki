[ps3netsrv](https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/ps3netsrv/bins) is a server application used to stream content from a remote server to the PS3.

Download: https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/ps3netsrv/bins

The communication is always started from the PS3. The server mounts the ISO or folder, and an ISO image is streamed to the PS3.

You need to copy your content to the following optional folders in the shared directory or in the same folder of the ps3netsrv:
<table>
<hr><td>Folder Name<td>Purpose<td>Contains
<tr><td>GAMES<td>Games in folder format (files extracted from BDVD)<td>Folders
<tr><td>PS3ISO<td>ISO images of PS3 blurays<td>ISO + Covers
<tr><td>PSXISO<td>ISO images (CUE/BIN) of PS1 CDs.<td>ISO + Covers
<tr><td>PS2ISO**<td>ISO images of PS2 DVDs or CDs.<td>ISO + Covers
<tr><td>PSPISO**<td>ISO images of PSP UMDs.<td>ISO + Covers
<tr><td>BDISO<td>ISO images of video blurays (decrypted).<td>ISO + Covers
<tr><td>DVDISO<td>ISO images of DVDs.<td>ISO + Covers
<tr><td>ROMS**<td>ROMS folder.<td>ROMs + Covers
<tr><td>GAMEI**<td>Folder to store PSN games extracted from packages.<td>Folders
<tr><td>PKG<td>Folder to store PS3 packages. Used to install games, DLC, homebrews, etc.<td>pkg files
<tr><td>MOVIES<td>Folder to store movies (MKV, DIVX, AVI, etc.).<td>Video Files
<tr><td>MUSIC<td>Folder to store music (MP3, WMA, WAV, etc.).<td>Audio Files
<tr><td>PICTURE<td>Folder to store photos (JPG, PNG, GIF, etc.)<td>Image Files
</table>
** These folders are supported only by webMAN MOD.
<br><br>
The folders are converted to ISO on demand by ps3netsrv when they are mounted.<br>
The folders require to have that specific name (in uppercase). Other folders be streamed too.

# Supported Backup Managers
There are 4 backup managers that support ps3netsrv protocol: multiMAN, webMAN, webMAN MOD and sMAN.<br>
You can find them on https://store.brewology.com/whatsnew.php
<br>
IRISMAN supports remote content if webMAN MOD is running.<br>
<br>
Each backup manager requires that you setup the IP address of the remote server and the port (38008 is the default).<br>
<br>
When the content is scanned by the backup manager, the PS3 connects to the remote server, reads the folder and the game appear in its game list.<br>
<br>
When a game is mounted, a netiso.sprx plugin is loaded and it starts the communication with the ps3netsrv.<br>
The ISO or the folder (converted to vISO) is streamed and mounted on the PS3 as **/dev_bdvd**<br>
<br>
Example: If you mount the folder **/net0/PKG**, the remote packages (*.pkg) can be installed normally from the mounted /dev_bdvd using the Package Manager on XMB, although the installation speed is a bit slow.<br>

# Other ports / forks
The ps3netsrv has been ported to multiple platforms (Windows, linux, FreeBSD, MacOS, PS3, Android, Java)<br>

ps3netsrv (webMAN MOD):<br>
https://github.com/aldostools/webMAN-MOD/tree/master/_Projects_/ps3netsrv

Docker container: https://github.com/shawly/docker-ps3netsrv

Xcode (macOS / Linux / FreeBSD 10):<br>
https://github.com/klahjn/ps3netsrvXCODE <br>
https://github.com/klahjn/macOSPS3NetServerGUI

Java / Android: https://github.com/jhonathanc/ps3netsrv-android

Google Go: https://github.com/xakep666/ps3netsrv-go

ps3netsrv modified for encrypted (3k3y/redump) isos: http://forum.redump.org/topic/14472

ps3netsrv modified for multiMAN: http://deanbg.com/ps3netsrv.zip

Original ps3netsrv by Cobra for Linux / Windows:<br>
https://github.com/Joonie86/Cobra-7.00/tree/master/446/PC/ps3netsrv
