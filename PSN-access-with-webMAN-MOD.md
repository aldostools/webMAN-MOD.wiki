webMAN MOD blocks the login access to PSN while the CFW syscalls are enabled.

This is a safety protection implemented to prevent that the user account or the system or both are banned from PSN because the system can flagged if it's detected running CFW. Disabling the CFW syscalls reduce the chances of being flagged.

DISCLAIMER: Online access with modified PS3 systems violates the terms of SEN/PSN service. The author of webMAN MOD discourages the access to PSN online services for cheating, get advantage or any other activity that infringe the terms implied by the EULA of the service provider.

## Risky Online Games

Popular games like Grand Theft Auto series, Call of Duty series, Destiny and other online games are some of the known titles that perform security checks agains CFW syscalls.

Additional checks may be performed in these and other games. It is uncertain what other checks are done.

## How to access PSN

1. Mount the game using webMAN MOD menu or web commands
2. Press R2 + △ to disable CFW syscalls (or disable using Evinat's CFW Tools menu)
3. Log into PSN
4. Launch the game

## How to mount another game

Method #1
1. Mount the game, disable CFW syscalls, log into PSN, Launch the game
2. Restart the system to restore CFW syscalls
3. Mount the game like step 1

Method #2
1. Mount the game, disable CFW syscalls, log into PSN, Launch the game
2. Return to XMB
3. Enable CFW syscalls using Create Syscalls option in Evilnat's CFW Tools menu
4. Mount the game like step 1

Method #3
1. Enable PS3MAPI in PAD shortcut section of /setup.ps3 and save settings (this is needed only once)
2. Mount the game, disable CFW syscalls, log into PSN, Launch the game
3. Return to XMB
4. Mount the game like step 2

## How to disable PSN access block

Delete `/dev_hdd0/tmp/wm_res/npsignin_plugin.rco` or rename it to prevent that webMAN MOD block the screen for Log In to PSN.

If Mamba 8.4 or Cobra 8.3 is used, rename also the file `/dev_blind/vsh/resource/npsignin_plugin.lck`
