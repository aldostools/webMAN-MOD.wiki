# webMAN MOD

webMAN MOD is a homebrew plugin for PlayStation®3 forked from the original webMAN/sMAN by DeanK with many features added.

The application provides extended services for PS3 console like web server, ftp server, file manager, netiso, ntfs, gamepad emulation, ps3mapi, tasks automation, memory debugger and more.

Our goal is to create an AIO plugin that includes many of the features available on the PS3 Scene in an easy and intuitive way. webMAN MOD is the result of the hard work of several users, developers and artists that collaborated with development, knowledge, resources, feedback & ideas.

# Background History

Following the PS3 jailbreak in 2010, an open source backup manager was released to the community allowing to copy and mount games directly on the PS3. Several forks were released to the public; most of them with minimal changes. Among them multiMAN and Iris Manager stood out among the rest because their new features, graphical interface, integrated ftp server and file manager.

Many companies found this was a new niche and tried to monetize this emerging market. Cobra developed an USB dongle that added outstanding features like ISO support, backups from recordable media discs, play from network storage, etc. To complete their product they contacted DeanK to develop a custom version of multiMAN that take advange of their payload. In 2012, multiMAN Cobra Manager (aka mmCM) was released along with multiMAN 4.0. In this process, DeanK learned a lot of experience with the APIs to handle the Cobra payload; although the payload itself was a secret.

In 2014, 4.x keys were leaked and flat_z with other developers disclosed how to create custom PSP minis and PS2 Classics. Cobra-USB lost most of their competitive advanges and retired from the market. Months later STLcardsWS -from PSX-PLACE- contacted the Cobra Team for an interview and asked them why not release the source code now that the product is not profitable. Cobra Team accepted and released a raw version of the source code. Weeks later, the lead programmer released a cleaned version of the [source code of Cobra 7.x](https://www.psx-place.com/threads/about-cobra-v7-xx-cfw-the-dongle-less-cobrausb.2389/) along with the first 4.46 CFW Cobra *dongle-less* and as bonus included new features like NTFS ISO support using the NTFS library developed by Estwald -author of Iris Manager.

With the new 4.46 Cobra available free and a lot of information included in the source code, a new revolution started in PS3, starting with the development of custom plugins like webMAN. Rebug Team released subsequents versions of Cobra payload merging the improvements from several developers.

DeanK with his vast experience in the GUI of Cobra payload, initially developed 2 plugins: ftp server and a web server that allowed mount games from XMB. Later to reduce memory usage, merged both plugins in one and called it webftp_server -known best as webMAN.