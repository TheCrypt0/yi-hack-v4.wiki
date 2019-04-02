Below you will find a getting started guide for the Yi-hack-v4 firmware.

**NOTE:** *The following method assumes you have already setup your camera using the official Yi app and added it to your WiFi network.*

## Supported Cameras

Yi-hack-v4 currently supports the following devices:

* Yi Home 17CN / 27US / 47US
* Yi 1080p Home
* Yi Dome
* Yi 1080p Dome
* Yi 1080p Cloud Dome
* Yi 1080p Outdoor

## Unsupported Cameras 

Yi-Hack-v4 currently **doesn’t** support the following devices:

* Yi 1080p Home v2

## Firmware Download

Yi-hack-v4 is in the early stages of development and the firmware and associated scripts are only available to supporters of the project while it's being tested.

To become a supporter please visit the projects [Discord server](https://discord.gg/upPsFWZ), [make a donation](https://paypal.me/TheCrypt0) and let @crypto know.

## Preparing the Firmware

Requirements:

1. A computer.
2. Micro SD Card and Reader.
3. One of the above supported cameras.

Format the SD card as ``FAT32`` place the firmware for your specific camera in the ``root`` of the SD card like the example below:

```
root
│ home_h20
│ rootfs_h20
```

**NOTE:** *Make sure the file names are not changed and do not contains any file extensions. On macOS use 'get info' on the files and make sure 'don't show extension' is disabled.*

## Flashing the Firmware

Place the prepared SD card back into the camera and power it on.  The orange light on the camera will begin to blink as the firmware is flashed to the camera.  After a short time the camera will start correctly and the blue status light should show (if enabled).

:tada: Congratulations you have now flashed your camera with Yi-Hack-v4.

## Accessing the Flashed Camera

You can obtain the ``camera_ip`` by  using the Yi app and navigate to Camera Settings > Network Info, looking in your routers DHCP table or use an app like Fing on iOS/Android to scan your network.

You should now be able to connect to the camera via any the following methods:

| Method        | Details                       |
| ------------- | ----------------------------- |
| Web.          | ``http://camera_ip``          |
| FTP.          | ``camera_ip``                 |
| SSH.          | ``ssh username@camera_ip``    |
| Telnet.       | ``telnet username@camera_ip`` |

 The default **username** and **password** are below:

| Username      | Password                   |
| ------------- | -------------------------- |
| root          | (none)                     |

**NOTE:** *It is HIGHLY recommended to change this password after connecting when using your camera as a full security camera that's connected for longer periods to your network!* To do so connect via SSH and use `passwd` to change it to a new one. We do not take responsibility for internet-hacked cameras if you don't change this!

**NOTE:** *If you had previously connected the camera to using the official Yi app you should still be able to access the camera as before*.

## Upgrading the Firmware

If a newer version of the firmware has been released there are a few methods available to update the camera. Upgrading your camera will most likely overwrite things like a custom set password or config files, make sure to remember what you've changed to later add those things back! As example the below mentioned autostart of viewd and rtspv4.

### Method 1.
Connect to the camera via ftp and navigate to the following directory:

``/tmp/sd``

Place the expanded files for your particular camera in this location. Make sure again to check the naming is exactly as downloaded removed any file extension.

Rebooting the camera (either through an ``ssh/telnet`` session) will start the upgrade process.

### Method 2.
Power off the camera and place the SD card into a computer and copy the expanded files into the root directory replacing any exiting firmware files. Place the SD card back into the camera and plug back into the power to start the upgrade process.

**NOTE:** *You cannot update the same version of the firmware due to the checks that are made during the boot process. If you need to reflash the same version you would need to downgrade first then perform the desired upgrade. This may change in the future.*

The upgrade process is likely to change and be added to the Web GUI in the future making the process simpler.

## Installing VIEWD and RSTPV4
viewd in combination with rtspv4 is used to get a functioning RTSP stream from the camera. This is useful for viewing the camera's stream on VLC or to connect the camera to your own security server as example.

**NOTE:** *viewd is currently closed source donationware and can't be compiled. This is mostly to prevent others from monetizing this function, as example Chinese sellers selling pre-hacked cameras and such. Sadly those exist... Keep in mind that you don't have to donate insane amounts! A single year of Yi-Cloud subscription already costs ~40$, to put things into perspective.*

Requirements:
* Join the Discord Server mentioned on the project's main page
* Donate any kind of amount (no minimum set): [PayPal](https://paypal.me/TheCrypt0)
* Mention Crypto on Discord to be a verified Supporter
* You should then get access to the #supporters channel

**NOTE:** *Please make sure to download the latest firmware pinned in the #supporters channel and flash it before continuing with any further steps!*

1. Download the latest version of viewd and rtspv4 from the Discord #supporters channel (releases should be pinned to the channel)
2. Extract the archive, you should now have a `bin` folder which needs to be uploaded to the camera
3. Connect to the camera via FTP (FileZilla, WinSCP, etc.), look above for username/password
4. Browse to `/home/yi-hack-v4`
5. Upload the `bin` folder, or upload the files inside `bin` to the already existing `bin` folder
6. Connect to the camera via SSH (PuttY, WinSCP, etc.)
7. Run the following commands:
```
cd /home/yi-hack-v4/bin
chmod +x rtspv4
chmod +x viewd
```
8. Run the command `camhash` and send the generated hash (among with your username and mail address) to Crypto via DM on Discord.

Example:
```
Hash:     5f41e07a31a340d88ee02f60d3b50d8dbb1f322c4a90cc6b24206b9ee8800efc
Username: MyCrazyUsername
Mail:     mail@example.com
```
9. You'll receive a `viewd_xxxxxxxx.lic` file which you have to copy to `/home/yi-hack-v4/etc` in order to continue.
10. Once done you can start viewd via the command `viewd -D`, this will start a daemonized version of viewd with no output
11. Now use `rtspv4` to start the RTSP server

You can now use the displayed URL to connect to the camera via VLC or any other software supporting RTSP-Streams!

## Autostart for VIEWD and RSTPV4
If you don't want to connect via SSH to manually start the RTSP stream you can enter one of the below mentioned commands to autostart those programs.
There are a few different versions you can choose from, one High quality stream and one Low quality stream. Choose the one you think is acceptable for you and then run the commands.

**NOTE:** *Make sure to follow the above mentioned "Installing VIEWD and RSTPV4", else this won't work!*

### HD STREAM ONLY
```
echo "viewd -S -D --no-lowres" >> /home/yi-hack-v4/script/system.sh
echo "rtspv4 -S -D --no-lowres" >> /home/yi-hack-v4/script/system.sh
```

### SD STREAM ONLY
```
echo "viewd -S -D --no-hires" >> /home/yi-hack-v4/script/system.sh
echo "rtspv4 -S -D --no-hires" >> /home/yi-hack-v4/script/system.sh
```

### HD AND SD STREAMS (not recommended)
```
echo "viewd -S -D" >> /home/yi-hack-v4/script/system.sh
echo "rtspv4 -S -D" >> /home/yi-hack-v4/script/system.sh
```

Once done you should be able to view the RTSP stream after a few seconds when booting up the camera.