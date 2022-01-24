![PhotoGUI](https://www.psx-place.com/attachments/upload_2019-4-24_19-20-21-png.17239/)

# How to setup of Photo GUI

1- Enable PS3HEN or use Cobra 8.3 on CFW or install Mamba 8.4 from [boot_mamba.pkg](https://github.com/aldostools/webMAN-MOD/releases/download/1.47.37/boot_mamba.pkg), disable Cobra and reboot.<br>
2- Go to `http://127.0.0.1/setup.ps3` and put a check mark on Photo GUI option. It should be checked by default.<br>
3- Also check Auto-Play option and press SAVE button.<br>
4- Create the folder `PICTURE` (all uppercase) in `/dev_usb000` (i.e. `/dev_usb000/PICTURE`)<br>
5- Refresh XML using `SELECT` + `L3`<br>
The covers of the games detected will be copied automatically to sub-folders in /dev_usb000/PICTURE<br>
If the image already exists in `/dev_usb000/PICTURE`, the image is not copied (saving few seconds in the scanning)<br>
6- Go to Photo column, browse to the USB device, copy all the images from the folders PS3ISO, PS2ISO, etc. to HDD.<br>
7- Go to the new folders created on HDD and rename them to PS3ISO, PS2ISO, etc. (the album name doesn't matter)<br>

# How to use Photo GUI

Once the images are installed on the hdd0, you just need to go to Photo column and hold `START` for few seconds on the image of game that you want to mount. The page will close automatically, mount the game and launch it.

Note: It only works for the images stored in hdd0. The images on USB need to be copied to HDD0 before you can use them.

webMAN MOD searches for the name of the image in the cached list of games `/dev_hdd0/tmp/wmtmp/slist.bin`

# How to stop using Photo GUI
Go to `http://127.0.0.1/setup.ps3` uncheck the option Photo GUI and SAVE.<br>
It will not create the images on `/dev_usb000/PICTURE` and if you press `START` on the photos it will not launch the games.
