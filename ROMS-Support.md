# Configuration
ROMS require [RetroArch](https://store.brewology.com/ahomebrew.php?brewid=152) and [PKGLAUNCHER](https://store.brewology.com/get/homebrew.php?id=310&fid=2183) installed. PKGLAUNCHER is installed automatically in the recent versions.<br>
For N64 roms, the emulator [salsa64 0.2.9](https://github.com/ricowp81/Salsa64/releases) or later must be installed.

The ROMS setting must be check-marked in the section "Scan for Content" of [/setup.ps3](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options)
![image](https://github.com/aldostools/webMAN-MOD/assets/974897/65069396-9852-4437-b2ec-735700ddb388)


ROMS are supported on internal hdd0, FAT32 USB devices, on ps3netsrv & using prepISO (ntfs/ext2/exFAT)
![image](https://github.com/aldostools/webMAN-MOD/assets/974897/244e2950-18d4-4680-af16-9ac60b263f52)


_Notes:_
- Some cores are only available on [RetroArch CE](https://store.brewology.com/ahomebrew.php?brewid=152). N64 roms require [salsa 0.2.9](https://github.com/ricowp81/Salsa64/releases) or later.
- NOT all cores play well on the PS3 (large majority play at full speed)
- ROMS subfolders can be all uppercase, lowercase or first letter capitalized. i.e. `/ROMS/SNES`, `/ROMS/snes` or `/ROMS/Snes`
- Since build 1.47.47, `/dev_hdd0/tmp/wm_res/roms_path.txt` can be used to specify which ROMS paths are allowed

# ROMS Paths
<table>
<tr><th>PATH<th>EMULATOR (Libretro Core)<th>REMARKS</tr>
<tr><td>/ROMS/PSX/<br>/ROMS/PCSX/<td><a href="https://github.com/HunterBowTen/retroarch-ps3/releases">pcsx_rearmed_libreatro_psl1ght.SELF</a><td>PS1<br>.bin/.cue</tr>

<tr><td>/ROMS/N64/<br>/salsa64<td><a href="https://github.com/ricowp81/Salsa64/releases">/dev_hdd0/game/SLSA00064</a><td>Nintendo 64 (N64)<br>.z64 .n64 .v64</tr>
<tr><td>/ROMS/SNES/<td>snes9x2010_libretro_ps3.SELF<br>
snes9x_next_libretro_ps3.SELF<br>
snes9x2005_plus_libretro_ps3.SELF<br>
snes9x2005_libretro_ps3.SELF<br>
snes9x_libretro_ps3.SELF<br>
mednafen_snes_libretro_ps3.SELF
<td>Super Nintendo<br>.smc .swc .fig .sfc .zip .gd3 .gd7 .dx2 .bsx</tr>
<tr><td>/ROMS/SNES9X/<td>snes9x_libretro_ps3.SELF<td>Super Nintendo (SNES9X)</tr>
<tr><td>/ROMS/SNES9X2005/<td>snes9x2005_plus_libretro_ps3.SELF<td>Super Nintendo (SNES9X 2005)</tr>
<tr><td>/ROMS/SNES9X2010/<td>snes9x2010_libretro_ps3.SELF<td>Super Nintendo (SNES9X 2010)</tr>
<tr><td>/ROMS/SNES9X_NEXT/<td>snes9x_next_libretro_ps3.SELF<td>Super Nintendo (SNES9X_NEXT)</tr>
<tr><td>/ROMS/MSNES/<td>mednafen_snes_libretro_ps3.SELF<td>Super Nintendo (MSNES)</tr>
<tr><td>/ROMS/NES/<td>fceumm_libretro_ps3.SELF<br>
nestopia_libretro_ps3.SELF<br>
quicknes_libretro_ps3.SELF
<td>Nintendo NES<br>.nes .unif .fds .unf</tr>
<tr><td>/ROMS/FCEUMM/<td>fceumm_libretro_ps3.SELF<td>Nintendo NES (FCEUMM)</tr>
<tr><td>/ROMS/NESTOPIA/<td>nestopia_libretro_ps3.SELF<td>Nintendo NES (Nestopia)</tr>
<tr><td>/ROMS/QNES/<td>quicknes_libretro_ps3.SELF<td>Nintendo NES (QNES)</tr>
<tr><td>/ROMS/GEN<br>/ROMS/GENESIS/<BR>/ROMS/MASTER/<td>
genesis_plus_gx_wide_libretro_ps3.SELF<br>
genesis_plus_gx_libretro_ps3.SELF<br>
picodrive_libretro_ps3.SELF
<td>SEGA Genesis</tr>
<tr><td>/ROMS/MEGAD<br>
/ROMS/MEGADRIVE/<br>
/ROMS/SEGACD/<td>
genesis_plus_gx_wide_libretro_ps3.SELF<br>
genesis_plus_gx_libretro_ps3.SELF<br>
picodrive_libretro_ps3.SELF
<td>SEGA Megadrive<br>.md .mdx .smd .gen .sms .gg .sg .bin .32x .68k</tr>
<tr><td>/ROMS/PICO/<td>picodrive_libretro_ps3.SELF<td>SEGA MS/MD/CD/32X (PicoDrive)</tr>
<tr><td>/ROMS/GG/<br>/ROMS/GGEAR<td>gearsystem_libretro_ps3.SELF<td>SEGA Game Gear</tr>
<tr><td>/ROMS/GEARBOY/<td>gearboy_libretro_ps3.SELF<td>SEGA Game Gear (GEARBOY)</tr>
<tr><td>/ROMS/SG1000/<td>bluemsx_libretro_ps3.SELF<td>SEGA SG-1000</tr>
<tr><td>/ROMS/GBA/<td>vba_next_libretro_ps3.SELF<br>mgba_libretro_ps3.SELF<td>Nintendo Gameboy Advance</tr>
<tr><td>/ROMS/VBA/<td>vba_next_libretro_ps3.SELF<td>Nintendo Gameboy Advance (VBA)<br>.gba</tr>
<tr><td>/ROMS/MGBA/<td>mgba_libretro_ps3.SELF<td>Nintendo Gameboy Advance (mGBA)</tr>
<tr><td>/ROMS/GB/<td>gambatte_libretro_ps3.SELF<br>
gearboy_libretro_ps3.SELF<br>
tgbdual_libretro_ps3.SELF
<td>Nintendo Gameboy<br>.gb .gbc .dmg</tr>
<tr><td>/ROMS/GBC/<td>gambatte_libretro_ps3.SELF<td>Nintendo Gameboy Color</tr>
<tr><td>/ROMS/GAMBATTE/<td>gambatte_libretro_ps3.SELF<td>Nintendo Gameboy (GAMBATTE)</tr>
<tr><td>/ROMS/VBOY/<td>mednafen_vb_libretro_ps3.SELF<td>Nintendo Virtual Boy<br>.vb .vboy</tr>
<tr><td>/ROMS/FBA/<td>fb_alpha_libretro_ps3.SELF<br>
fbalpha_libretro_ps3.SELF<br>
fbalpha2012_libretro_ps3.SELF
<td>Arcade (FB Alpha)</tr>
<tr><td>/ROMS/FBA2012/<td>fbalpha2012_libretro_ps3.SELF<td>Arcade (FBA 2012)</tr>
<tr><td>/ROMS/FBNEO/<td>fbneo_libretro_ps3.SELF<td>Arcade (FinalBurn Neo)</tr>
<tr><td>/ROMS/NEOCD/<td>neocd_libretro_ps3.SELF<td>Neo Geo CD (NeoCD)<br>.chd</tr>
<tr><td>/ROMS/NEO/<br>/ROMS/NEOGEO/<td>fbneo_light_libretro_ps3.SELF<br>
fbneo_libretro_ps3.SELF<br>
neocd_libretro_ps3.SELF
<td>Neo Geo (FinalBurn Neo)<br>.7z<br>
NeoGeo & CPS Systems only</tr>
<tr><td>/ROMS/NGP/<br>/ROMS/NGPC/<td>mednafen_ngp_libretro_ps3.SELF<td>Neogeo Pocket<br>.ngp .ngc</tr>
<tr><td>/ROMS/MAME/<td>
mame2003_libretro_ps3.SELF<br>
mame2000_libretro_ps3.SELF<br>
mame2003_plus_libretro_ps3.SELF<br>
mame2003_midway_libretro_ps3.SELF<br>
mame078_libretro_ps3.SELF
<td>Arcade (MAME)</tr>
<tr><td>/ROMS/MAME078/<td>mame078_libretro_ps3.SELF<td>Arcade (MAME 0.78)</tr>
<tr><td>/ROMS/MAME2000/<td>mame2000_libretro_ps3.SELF<td>Arcade (MAME 2000)</tr>
<tr><td>/ROMS/MAME2003/<td>mame2003_libretro_ps3.SELF<td>Arcade (MAME 2003)</tr>
<tr><td>/ROMS/MAMEPLUS/<td>mame2003_plus_libretro_ps3.SELF<td>Arcade (MAME 2003 Plus)</tr>
<tr><td>/ROMS/MIDWAY/<td>mame2003_midway_libretro_ps3.SELF<td>Arcade (MAME 2003 Midway)</tr>
<tr><td>/ROMS/QUAKE/<td>tyrquake_libretro_ps3.SELF<td>iD Software - Quake<br>.pak</tr>
<tr><td>/ROMS/DOOM/<td>prboom_libretro_ps3.SELF<td>iD Software - Doom<br>.wad .iwad</tr>
<tr><td>/ROMS/PCE/<td>mednafen_pce_fast_libretro_ps3.SELF<td>NEC PC Engine<br>.pce</tr>
<tr><td>/ROMS/PCECD/<td>mednafen_pce_fast_libretro_ps3.SELF<td>NEC PC Engine CD</tr>
<tr><td>/ROMS/PCFX/<td>mednafen_pcfx_libretro_ps3.SELF<td>NEC PC Engine FX</tr>
<tr><td>/ROMS/SGX/<td>mednafen_supergrafx_libretro_ps3.SELF<br>mednafen_pce_libretro_ps3.SELF<td>NEC PC Engine SuperGrafx</tr>
<tr><td>/ROMS/ATARI/<td>stella_libretro_ps3.SELF<td>Atari 2600</tr>
<tr><td>/ROMS/STELLA/<td>stella2014_libretro_ps3.SELF<td>Atari 2600 (Stella 2014)<br>.a26</tr>
<tr><td>/ROMS/ATARI2600/<td>stella_libretro_ps3.SELF<br>stella2014_libretro_ps3.SELF<td>Atari 2600</tr>
<tr><td>/ROMS/ATARI800/<td>atari800_libretro_ps3.SELF<br>a5200_libretro_ps3<td>Atari 5200<br>.xfd .atr .atx .cdm .cas .a52 .xex</tr>
<tr><td>/ROMS/ATARI5200/<td>a5200_libretro_ps3<br>atari800_libretro_ps3.SELF<td>Atari 5200</tr>
<tr><td>/ROMS/ATARI7800/<td>prosystem_libretro_ps3.SELF<td>Atari 7800</tr>
<tr><td>/ROMS/HATARI/<td>hatari_libretro_ps3.SELF<td>Atari ST (HATARI)</tr>
<tr><td>/ROMS/LYNX/<td>mednafen_lynx_libretro_ps3.SELF<td>Atari Lynx</tr>
<tr><td>/ROMS/JAGUAR/<td>virtualjaguar_libretro_ps3.SELF<td>Atari Jaguar<br>.j64 .jag .abs .cof</tr>
<tr><td>/ROMS/HANDY/<td>handy_libretro_ps3.SELF<td>Atari Lynx (HANDY)<br>.lnx</tr>
<tr><td>/ROMS/AMIGA/<br>/ROMS/CD32/<td>puae_libretro_ps3.SELF<td>Commodore AMIGA<br>.adf .dms .fdi .ipf .uae</tr>
<tr><td>/ROMS/VICE/<br>/ROMS/X64/<td>vice_x64_libretro_ps3.SELF<td>Commodore 64<br>.d64 .d71 .d80 .d81 .d82 .g64  .g41 .x64 .t64 .tap<br>.prg .p00 .crt .d6z .d7z .d8z .g6z .g4z .x6z</tr>
<tr><td>/ROMS/X64SC/<td>vice_x64sc_libretro_ps3.SELF<td>Commodore C64 SuperCPU</tr>
<tr><td>/ROMS/XSCPU64/<td>vice_xscpu64_libretro_ps3.SELF<td>Commodore C64 SuperCPU</tr>
<tr><td>/ROMS/X64DTV/<td>vice_x64dtv_libretro_ps3.SELF<td>Commodore C64 Direct to TV</tr>
<tr><td>/ROMS/X128/<td>vice_x128_libretro_ps3.SELF<td>Commodore C128</tr>
<tr><td>/ROMS/XCBM2/<td>vice_xcbm2_libretro_ps3.SELF<td>Commodore CBM-II</tr>
<tr><td>/ROMS/XCBM25X0/<BR>/ROMS/XCBM5/<td>vice_xcbm5x0_libretro_ps3.SELF<td>Commodore CBM-II 5x0</tr>
<tr><td>/ROMS/XPET/<td>vice_xpet_libretro_ps3.SELF<td>Commodore PET</tr>
<tr><td>/ROMS/XPLUS4/<td>vice_xplus4_libretro_ps3.SELF<td>Commodore PLUS/4</tr>
<tr><td>/ROMS/XVIC/<td>vice_xvic_libretro_ps3.SELF<td>Commodore VIC-20</tr>
<tr><td>/ROMS/FMSX/<td>fmsx_libretro_ps3.SELF<br>bluemsx_libretro_ps3.SELF<td>Microsoft MSX (fMSX)<br>.rom .ri .mx1 .mx2 .col .sc</tr>
<tr><td>/ROMS/BMSX/<BR>/ROMS/MSX/<BR>/ROMS/MSX2/<BR>/ROMS/BLUEMSX/<td>bluemsx_libretro_ps3.SELF<td>Microsoft MSX</tr>
<tr><td>/ROMS/COLECO/<td>gearcoleco_libretro_ps3.SELF<td>Coleco ColecoVision</tr>
<tr><td>/ROMS/O2EM<td>o2em_libretro_ps3.SELF<td>Magnavox Odyssey²</tr>
<tr><td>/ROMS/INTV/<td>freeintv_libretro_ps3.SELF<td>Mattel IntelliVision</tr>
<tr><td>/ROMS/ZX81/<td>81_libretro_ps3.SELF<td>Sinclair ZX81<br>.p .tzx .t81</tr>
<tr><td>/ROMS/FUSE/<td>fuse_libretro_ps3.SELF<td>Sinclair Spectrum (FUSE)</tr>
<tr><td>/ROMS/2048/<td>2048_libretro_ps3.SELF<td>2048</tr>
<tr><td>/ROMS/CAP32/<td>cap32_libretro_ps3.SELF<td>Amstrad - CPC (Caprice32)<br>.dsk .sna .tap .cdt .voc</tr>
<tr><td>/ROMS/CANNONBALL/<td>cannonball_libretro_ps3.SELF<td>Cannonball</tr>
<tr><td>/ROMS/NXENGINE/<td>nxengine_libretro_ps3.SELF<td>Cave Story (NXEngine)<br>.exe</tr>
<tr><td>/ROMS/DOS/<td>dosbox_libretro_ps3.SELF<td>DOSBox</tr>
<tr><td>/ROMS/DOSBOX/<td>dosbox_svn_libretro_ps3.SELF<br>dosbox_libretro_ps3.SELF<td>DOSBox SVN</tr>
<tr><td>/ROMS/GME/<td>gme_libretro_ps3.SELF<td>Game Music Emu</tr>
<tr><td>/ROMS/GW/<td>gw_libretro_ps3.SELF<td>Handheld Electronic (GW)<br>.mgw</tr>
<tr><td>/ROMS/JAVAME/<br>/ROMS/JME/<br>/ROMS/SQUIRREL/<td>squirreljme_libretro_ps3.SELF<td>Java ME (SquirrelJME)<br>.jar</tr>
<tr><td>/ROMS/JUMP/<td>jumpnbump_libretro_ps3.SELF<td>Jump 'n Bump</tr>
<tr><td>/ROMS/MU/<br>/ROMS/PALM/<td>mu_libretro_ps3.SELF<td>Palm OS (Mu)<br>.prc .pqa .img</tr>
<tr><td>/ROMS/POKEMINI/<td>pokemini_libretro_ps3.SELF<td>Portable Pokémon Mini</tr>
<tr><td>/ROMS/SCUMMVM/<td>scummvm_libretro_ps3.SELF<td>ScummVM</tr>
<tr><td>/ROMS/THEODORE/<td>theodore_libretro_ps3.SELF<td>Thomson MO/TO (THEODORE)</tr>
<tr><td>/ROMS/VECX/<td>vecx_libretro_ps3.SELF<td>Vectrex<br>.vec</tr>
<tr><td>/ROMS/WSWAM/<br>/ROMS/WSWAMC/<td>mednafen_wswan_libretro_ps3.SELF<td>WonderSwan<br>.ws .wsc</tr>
</table>

Not real RetroArch cores, but the following folders are also scanned under ROMS section. These can be used to show extra PlayStation games in a separated list or to allow list large catalogs taking the advantage of the large memory allocation of this section.
<table>
<tr><th>PATH<th>REMARKS</tr>
<tr><td>/ROMS/PSXISO/<td>PlayStation CUE/BIN images</tr>
<tr><td>/ROMS/PS2ISO/<td>PlayStation 2 ISO images & PS2 Classics .BIN.ENC</tr>
<tr><td>/ROMS/PS3ISO/<td>PlayStation 3 ISO images</tr>
<tr><td>/ROMS/PSPISO/<td>PlayStation Portable ISO images</tr>
</table>

Cores formerly included in RetroArch but not supported on PS3:
<table>
<tr><th>PATH<th>EMULATOR (Libretro Core)<th>REMARKS</tr>
<tr><td>/ROMS/BK/<td>bk_libretro_ps3.SELF<td>Elektronika - BK-0010/BK-0011(M)</tr>
<tr><td>/ROMS/BOMBER/<br>/ROMS/MRBOOM/<td>mrboom_libretro_ps3.SELF<td>Bomberman (Mr.Boom)</tr>
<tr><td>/ROMS/ECWOLF/<td>ecwolf_libretro_ps3.SELF<td>Wolfenstein 3D (ECWolf)</tr>
<tr><td>/ROMS/FREECHAF/<td>freechaf_libretro_ps3.SELF<td>Fairchild ChannelF (FreeChaF)<br>.chf</tr>
<tr><td>/ROMS/GPSP/<td>gpsp_libretro_ps3.SELF<td>Nintendo - Game Boy Advance (gpSP)</tr>
<tr><td>/ROMS/LUA/<td>lutro_libretro_ps3.SELF<td>Lua Engine (Lutro)<br>.lutro .lua</tr>
<tr><td>/ROMS/DS/<br>/ROMS/DESMUME/<td>desmume2015_libretro_ps3.SELF<td>Nintendo DS (DESMUME)</tr>
<tr><td>/ROMS/NEKOP2/<td>nekop2_libretro_ps3.SELF<td>NEC - PC-98 (Neko Project II)</tr>
<tr><td>/ROMS/NP2KAI/<td>np2kai_libretro_ps3.SELF<td>NEC - PC-98 (Neko Project II Kai)</tr>
<tr><td>/ROMS/QUAKE2/<td>vitaquake2_libretro_ps3.SELF<td>iD Software - Quake2</tr>
<tr><td>/ROMS/TGBDUAL/<td>tgbdual_libretro_ps3.SELF<td>Nintendo Gameboy (TGBDUAL)</tr>
<tr><td>/ROMS/UZEM/<td>uzem_libretro_ps3.SELF<td>Uzebox (Uzem)<br>.uze</tr>
<tr><td>/ROMS/X1/<td>x1_libretro_ps3.SELF<td>Sharp X1 (X Millennium)</tr>
</table>

The ROMS folder names listed on XMB are obtained from `/dev_hdd0/tmp/wm_lang/LANG_ROMS.TXT`


# ROMS File Extensions
The supported ROMS extensions are defined in `/dev_hdd0/tmp/wm_res/roms_extensions.txt`

Each core in RetroArch defines the allowed file extensions in the `info` files.

PKGLAUNCH maps the emulator core based in the folder name. If the folder is not detected, a core will be mapped based on the file extension.

N64 roms should be `.z64` `.n64` or `.v64`

# ROMS Alias
Since version 1.47.46e it's possible to show a custom game name read from `gamelist.txt` placed in the same folder of the ROMS.
This feature is useful for emulators that use romsets with specific names like FBA or MAME.

This is an example of gamelist.txt. Add one game per line:
```
romfile1.ext [description 1]
romfile2.ext [description 2]
romfile3.ext [description 3]
```

# Covers & Media Files
Since version 1.47.27 the ROMS support the display of the following custom media files when mounted:

The current covers of ROMS in PNG format will be used as ICON0.PNG (JPG will show the default icon)<br>
`<rom-full-path-without-file-extension>`.PNG or `<rom-full-path-without-file-extension>`.png (320x176)<br>
`<rom-full-path-without-file-extension>`.PIC1.PNG will be used as screen background [HD] (1920x1080)<br>
`<rom-full-path-without-file-extension>`.PIC0.PNG will be used as overlay picture [HD only] (1000x560)<br>
`<rom-full-path-without-file-extension>`.PIC2.PNG will be used as overlay picture [SD only] (310x250)<br>
`<rom-full-path-without-file-extension>`.ICON1.PAM will be used for animated icon (320x176)<br>
`<rom-full-path-without-file-extension>`.SND0.AT3 will be used for background music on XMB<br>

Note: ICON1.PAM + SND0.AT3 should not exceed 2.4MB

# Multi Gameboot Mod
webMAN MOD supports custom gameboot per system when a ROM is mounted.
This feature uses the `custom_render_plugin.rco` from DeViL303's [Multi Gameboot Mod](https://www.psx-place.com/threads/ps3-xmb-mod-now-have-individual-gameboots-for-each-emulator-system-homebrew-launched.33240/)

[![20 Gameboots Animations](https://i.ytimg.com/vi/nYwdPTvZruk/mqdefault.jpg)](https://youtu.be/nYwdPTvZruk)

This Mod is included in [Ultimate Toolbox by DeViL303](https://store.brewology.com/ahomebrew.php?brewid=326).

A multi gameboot package installer with gameboot animations per emulator for firmwares [4.84-4.88](https://github.com/aldostools/Resources/releases/download/XMB_Randomizers/install_multi_gameboot_req_dev_blind_enabled.pkg) and [4.89-4.91](https://github.com/aldostools/Resources/releases/download/XMB_Randomizers/install_multi_gameboot_req_dev_blind_enabled_for_4.89-4.91.pkg) can be installed manually or directly from the XMB online updater.

The file `custom_render_plugin.rco` must be copied to `/dev_blind/vsh/resource`<br>
The patched `game_ext_plugin.sprx`, the sounds and media files should be copied to `/dev_hdd0/tmp/gameboot.`<br>

The following media files are copied to PKGLAUNCH when a game is mounted:
```
***_ICON1.PAM, ***_SND0.AT3, ***_PIC0.PNG, ***_PIC1.PNG, ***_PIC2.PNG
```

*** is the 3 letter code of the emulator: rom, sns, nes, gba, gby, gen, neo, mam, fba, pce, ata, cmd, ids.

