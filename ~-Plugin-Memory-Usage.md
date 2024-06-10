webMAN Memory Usage sets the amount of memory allocated grouping of content in "webMAN Games" during scanning of games.

In [Setup](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options#idps--mem-setup) expand IDPS & MEM Setup.<br>
![image](https://github.com/aldostools/webMAN-MOD/assets/974897/5d66e0a4-7333-45ab-939d-08d1b582dc02)

=> This is the memory allocated to each group when 3072KB [MC] is selected:
* <b>PSX = 512KB</b> or 768KB if MAX PSX+ is selected (approx. +800 games)
* <b>PSP = 256KB</b> or 768KB if MAX PSP+ is selected (approx. +400 games)
* <b>PS2 = 384KB</b> or 768KB if MAX PS2+ is selected (approx. +600 games)
* <b>BLU = 512KB</b> or 768KB if MAX BLU+ is selected (approx. +800 items)
* <b>PS3 = 1408KB</b> or the remaining memory to complete 3072KB (3MB) (approx. +1200 games)

<b>ROMS</b> group allocates the same memory allocated for PS3 for each emulator directory.<br>

The extended memory is used during ftp file transfers, scanning of content & listing of files.

Uncheck the unused groups in /setup.ps3 to allocate more PS3/ROMS memory.

<ul><details>
<summary>Memory usage when 3072KB [MC] option is disabled.</summary>
<table>
<tr><td>Mem. Profile<td>PS3<td>PSX<td>PSP*<td>PS2<td>BLU**<td>Total Alloc<td>FTP</tr>
<tr><td>MIN<td>128K<td>32K<td>32K<td>64K<td>64K<td>256K<td>128K</tr>
<tr><td>MIN in Lite Edition<td>192K<td>32K<td>32k<td>64K<td>64K<td>320K<td>128K</tr>
<tr><td>MIN+<td>320K<td>32K<td>32k<td>64K<td>64K<td>512K<td>128K</tr>
<tr><td>Standard<td>448K<td>160K<td>32k<td>64K<td>192K<td>896K<td>128K</tr>
<tr><td>MAX<td>640K<td>256K<td>64K<td>128K<td>192K<td>1280K<td>256K</tr>
<tr><td>Max PS3+<td>1088K<td>32K<td>32K<td>64K<td>64K<td>1280K<td>128K</tr>
<tr><td>Max PSX+<td>368K<td>720K<td>64K<td>64K<td>64K<td>1280K<td>128K</tr>
<tr><td>Max BLU+<td>368K<td>64K<td>64K<td>64K<td>720K<td>1280K<td>128K</tr>
<tr><td>Max PSP+<td>368K<td>64K<td>720K<td>64K<td>64K<td>1280K<td>128K</tr>
</table>
* The Bluray group lists content for DVDISO, BDISO and BDFILE (this include pkg & videos stored in ntfs)

Each 64K allows the listing of *approximately* 100 games.

<b>IMPORTANT:</b> Use ``3072KB [MC]`` option to extend the memory up to 3MB using memory from a VSH memory container<br>
TIP: The container ``4 - bg`` is recommended (this is the default setting since build 1.47.39).
</details></ul>

## How to change the Plugin Memory Usage

1. Go to webMAN Setup, then select **PS3 webMAN [Setup]**<br>
Or open [http://0/setup.ps3](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options) in the PS3 Internet browser
2. Expand the section **IDPS & MEM Setup**
3. Click on the drop down list "webMAN memory usage [***KB]"
4. Select the memory profile and save the settings.<br>
e.g. For max PS2 games select "MAX PS2+ (368K PS3 + 768K PS2)

For extended 3MB from memory containers:

5. Click on the drop down list "3072KB [MC]"
6. Select "4-bg"
7. Save the settings and close the browser.

Since webMAN MOD 1.47.39 has enabled the option "3072KB [MC]" by default with (4-bg) on new installations.