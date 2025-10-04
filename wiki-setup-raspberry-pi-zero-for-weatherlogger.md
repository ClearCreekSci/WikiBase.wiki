<-- [Back to weather logger project electronics](https://github.com/ClearCreekSci/CcsWeatherDataLogger/tree/main/electronics)

# Setting up a Raspberry Pi Zero W or Raspberry Pi Zero W 2 for the Weather Data Logger

Once you have purchased the items on the [bill of materials](https://github.com/ClearCreekSci/WikiBase/wiki/wiki-weatherlogger-bill-of-materials), you will need to install an operating system on an SD card and set some configuration options. To do so, you need some additional equipment that you probably already own as shown in the next section.

## Additional Equipment

 You will need access to the following:

* A personal computer running Windows, macOS or Linux
* A computer monitor with an HDMI connector
* A computer keyboard.

The following additional items are also required:


|Manufacturer|Model|Description|Quantity|Example|Notes|
|------------|-----|-----------|--------|-------|-----|
|Multiple|USB to Micro SD|Adapter to read Micro SD card using USB|1|https://www.newegg.com/wavlink-cr3002-2-in-1/p/0DS-00AV-00004|
|Multiple|HDMI to HDMI-mini|Adapter to connect a video monitor to the Raspberry Pi|1|https://www.microcenter.com/product/690852/raspberry-pi-mini-hdmi-male-to-hdmi-female-05-ft||
|Multiple|OTG Cable micro-USB|Adapter to connect a keyboard to the Raspberry Pi|1|https://www.microcenter.com/product/624026/inland-micro-usb-(type-b)-male-to-usb-20-(type-a)-female-slim-otg-adaptor-for-smartphone-or-tablet-6-in-black||


General instructions for setting up different versions of the Raspberry Pi can be found on the [official Raspberry Pi website](https://www.raspberrypi.com/documentation/computers/getting-started.html). You may find those instructions useful as you go through the Clear Creek Scientific specific instructions that follow.

* [Using Windows PC](#installing-the-raspberry-pi-operating-system-using-a-windows-pc)
* [Using macOS](#installing-the-raspberry-pi-operating-system-using-an-apple-computer)
* [Using Debian, Ubuntu or another Debian derivative](#installing-the-raspberry-pi-operating-system-using-a-debian-pc)
* [Using another Linux distribution](#installing-the-raspberry-pi-operating-system-using-another-linux-distribution)

# Installing the Raspberry Pi operating system using a Windows PC

## Download and Install the Raspberry Pi Imager software

You will use your Windows PC to download an operating system image and write it to the micro SD card

* Visit the [Raspberry Pi software](https://www.raspberrypi.com/software/) website to download the Raspberry Pi Imager application to your Windows PC.
* Once downloaded, run the installer.
* Once installed, run the application.

## Install the Operating System on the micro SD card

Before completing the following steps, insert the micro SD card into the USB adapter and insert the USB adapter into a free USB slot on the computer. Then do the following inside the running Imager application:

* Select either "Raspberry Pi Zero" or "Raspberry Pi Zero 2" for the Raspberry Pi Device, depending on which version of the board you purchased. The version is printed on the underside of the board if you don't know which one you have.
* Select "Raspberry Pi OS Lite (32-bit)" for the Operating System (you may have to look under the "Raspberry Pi OS (other)" option
* Select the inserted SD card for Storage
* Click "NEXT"
* Select "Edit Settings" when asked
  * On the "General" tab (default), 
    * Set the hostname for the Raspberry Pi. The name can't contain any punctuation or spaces, other than a hyphen '-'. The hostname you set here will be the name that shows up when searching for the Raspberry Pi with a Bluetooth scan. Make the name something you'll remember, like "weather-station".
    * Choose a user name and password. We suggest using a strong password for security and storing the user name and password in a secure location in case you forget them and have to repeat the above steps.
    * Configure the wireless LAN to match your local wifi settings, including the country code.
    * If desired, set the other values
  * On the "Services" tab
    * Check the "Enable SSH" box
* Save your changes
* Click "YES" to apply the OS customisation changes.
* Click "YES" to continue and allow the operating system to be installed on the card.

Once the operating system is written to the micro SD card, remove it from the PC and insert it into the Raspberry Pi. Congratulations! Your Raspberry Pi is now ready to install the Clear Creek Scientific software of your choice.


# Installing the Raspberry Pi operating system using an Apple computer

You will use your Apple computer to download an operating system image and write it to the micro SD card

## Download and Install the Raspberry Pi Imager software

* Visit the [Raspberry Pi software](https://www.raspberrypi.com/software/) website to download the Raspberry Pi Imager application to your Apple computer.
* Once downloaded, run the installer.
* Once installed, run the application.

## Install the Operating System on the micro SD card

Before completing the following steps, insert the micro SD card into the USB adapter and insert the USB adapter into a free USB slot on the computer. Then do the following inside the running Imager application:

* Select either "Raspberry Pi Zero" or "Raspberry Pi Zero 2" for the Raspberry Pi Device, depending on which version of the board you purchased. The version is printed on the underside of the device if you don't know which one you have.
* Select "Raspberry Pi OS Lite (32-bit)" for the Operating System (you may have to look under the "Raspberry Pi OS (other)" option
* Select the inserted SD card for Storage
* Click "NEXT"
* Select "Edit Settings" when asked
  * On the "General" tab (default), 
    * Set the hostname for the Raspberry Pi. The name can't contain any punctuation or spaces, other than a hyphen '-'. The hostname you set here will be the name that shows up when searching for the Raspberry Pi with a Bluetooth scan. Make the name something you'll remember, like "weather-station".
    * Choose a user name and password. We suggest using a strong password for security and storing the user name and password in a secure location in case you forget them and have to repeat the above steps.
    * Configure the wireless LAN to match your local wifi settings, including the country code. Although the imager program offers to configure the LAN settings from the values on your Apple computer, that option doesn't always work, so it is best to configure them manually.
    * If desired, set the other values
  * On the "Services" tab
    * Check the "Enable SSH" box
* Save your changes
* Click "YES" to apply the OS customisation changes.
* Click "YES" to continue and allow the operating system to be installed on the card.

Once the operating system is written to the micro SD card, remove it from the PC and insert it into the Raspberry Pi. Congratulations! Your Raspberry Pi is now ready to install the Clear Creek Scientific software of your choice.


# Installing the Raspberry Pi operating system using a Debian-based PC (includes Ubuntu etc.)

You will use your Debian-based computer to download an operating system image and write it to the micro SD card.

## Download and Install the Raspberry Pi Imager software

* Visit the [Raspberry Pi software](https://www.raspberrypi.com/software/) website to download the Raspberry Pi Imager application to your PC.
* Once downloaded, use dpkg or apt to install the application.
* Once installed, run the application.

## Install the Operating System on the micro SD card

Before completing the following steps, insert the micro SD card into the USB adapter and insert the USB adapter into a free USB slot on the computer. Then do the following inside the running Imager application:

* Select either "Raspberry Pi Zero" or "Raspberry Pi Zero 2" for the Raspberry Pi Device, depending on which version of the board you purchased. The version is printed on the underside of the device if you don't know which one you have.
* Select "Raspberry Pi OS Lite (32-bit)" for the Operating System (you may have to look under the "Raspberry Pi OS (other)" option
* Select the inserted SD card for Storage
* Click "NEXT"
* Select "Edit Settings" when asked
  * On the "General" tab (default), 
    * Set the hostname for the Raspberry Pi. The name can't contain any punctuation or spaces, other than a hyphen '-'. The hostname you set here will be the name that shows up when searching for the Raspberry Pi with a Bluetooth scan. Make the name something you'll remember, like "weather-station".
    * Choose a user name and password. We suggest using a strong password for security and storing the user name and password in a secure location in case you forget them and have to repeat the above steps.
    * Configure the wireless LAN to match your local wifi settings, including the country code.
    * If desired, set the other values
  * On the "Services" tab
    * Check the "Enable SSH" box
* Save your changes
* Click "YES" to apply the OS customisation changes.
* Click "YES" to continue and allow the operating system to be installed on the card.

Once the operating system is written to the micro SD card, remove it from the PC and insert it into the Raspberry Pi. Congratulations! Your Raspberry Pi is now ready to install the Clear Creek Scientific software of your choice.


# Installing the Raspberry Pi operating system using another Linux distribution

You will use your Linux-based computer to download an operating system image and write it to the micro SD card.

Download the [Raspberry Pi OS Lite 32-bit](https://www.raspberrypi.com/software/operating-systems/) image from the Raspberry Pi web site.

If the downloaded image name ends with `.xz`, decompress the image with the following command:

`xz -d <image file name>`

If xz is not installed in your distribution, or the image was compressed using a different format than xz, you will need to read your distribution documentation to see how to decompress the image.

After downloading the image file, insert the micro SD card into the USB adapter and insert the USB adapter into a free USB slot on the Linux computer.

Run the `dmesg` command to see the device to which the sd card is assigned. Some distributions require you to run dmesg as root. You should see something similar to the following:

```
[1561490.583390] usb-storage 2-1.5:1.0: USB Mass Storage device detected
[1561490.583872] scsi host6: usb-storage 2-1.5:1.0
[1561491.606647] scsi 6:0:0:0: Direct-Access     Generic  STORAGE DEVICE   0272 PQ: 0 ANSI: 0
[1561491.607304] sd 6:0:0:0: Attached scsi generic sg7 type 0
[1561491.744040] sd 6:0:0:0: [sdg] 60579840 512-byte logical blocks: (31.0 GB/28.9 GiB)
[1561491.745427] sd 6:0:0:0: [sdg] Write Protect is off
[1561491.745437] sd 6:0:0:0: [sdg] Mode Sense: 0b 00 00 08
[1561491.746787] sd 6:0:0:0: [sdg] No Caching mode page found
[1561491.746796] sd 6:0:0:0: [sdg] Assuming drive cache: write through
[1561491.767764]  sdg: sdg1
[1561491.767865] sd 6:0:0:0: [sdg] Attached SCSI removable disk
```

The above lines indicate that the micro SD card is assigned to `/dev/sdg`. Your SD card will probably be assigned to a different device name, depending on the number of devices connected to your computer.

Run the command `mount` and look through the output to see if the device to which your SD card was assigned is listed. New cards, without an operating system, should not show up in the list. If you do see your SD card in the list, unmount it using the following command:

`umount <device name>`

where `<device name>` is `/dev/` followed by the name you observed when running dmesg.

From the directory to which you downloaded the Raspberry Pi image, run the following command to copy the image to the micro SD card:

`sudo dd if=<decompressed image file name> of=<device name> status=progress`

where `<decompressed image file name>` is the name of the file you downloaded and decompressed and `<device name>` is `/dev/` followed by the name you observed when running dmesg.

Once the operating system is written to the micro SD card, remove it from the PC and insert it into the Raspberry Pi.

Use the HDMI adapter to connect the mini-HDMI port on the Raspberry Pi Zero to the HDMI port on a PC monitor. Use the USB adapter to connect one of the USB micro B ports to a PC keyboard. The other USB micro B port will be used with the power adapter to power on the Raspberry Pi Zero.

Plug the power supply into the Raspberry Pi and wait for it to boot. You should see various startup messages. Once it is booted, you should see a text-based configuration menu pop up. Use the arrow keys and the enter key on the attached keyboard to choose select a keyboard layout. If you want something other than a UK-based keyboard, select "Other" and click through the desired options. Note that after clicking OK, you may have to wait a minute while the Raspberry Pi configures the keyboard.

After keyboard configuration, you should see a request for a user name. Enter your desired user name and select "Ok" to continue. You should then enter a password when asked. Verify the password when asked. We suggest using a strong password for security and storing the user name and password in a secure location in case you forget them.

You will then be prompted to enter the newly chosen credentials to login into the Raspberry Pi. Enter the credentials and then run the following command:

`sudo raspi-config`

You should see a text-based menu pop up.

Use the arrow keys and the enter key on the attached keyboard to choose "System Options", then select "Wireless LAN". At the next prompt, choose the proper country and select "Ok". Enter the SSID of your home wifi access point and then the passphrase when asked. On selecting "Ok", you will return to the main menu.

Select "System Options" again, then select "Hostname". Follow the instructions given to enter a hostname. Make the name something you'll remember, like "weather-station". On selecting "Ok", you will return to the main menu.

Scroll down to "Interface Options", then select "SSH". Answer "Yes".

Once the main menu has returned, scroll down and select "Advanced Options". From there, choose "Expand Filesystem". After some messages are displayed, you should see a dialog indicating that the root partition has been resized and the filesystem will be enlarged on the next boot.

Upon return to the main menu, select "Finish"

Answer "Yes" when asked if you would like to reboot.

Once the Pi has rebooted and you have logged in, you can verify that the ssh server is running by typing the following:

`> ps -e | grep ssh`

If you see a line similar to the following, the ssh server is running:

`964 ?       00:00:00 sshd`

Run the following command:

`ip addr show`

You should see output similar to the following:

```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether b8:27:eb:64:aa:f2 brd ff:ff:ff:ff:ff:ff
    inet 192.168.200.67/24 brd 192.168.200.255 scope global dynamic noprefixroute wlan0
       valid_lft 83935sec preferred_lft 83935sec
    inet6 fe80::2d24:987c:9826:8793/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever192.168.200.67
```

Make a note of the IP (inet) address under wlan0. In the example above, the IP address is `192.168.200.67`. Your address will most likely be different. You will need this address later when connecting to the Raspberry Pi with ssh. Congratulations! Your Raspberry Pi is now ready to install the Clear Creek Scientific software of your choice.

<-- [Back to weather logger project electronics](https://github.com/ClearCreekSci/CcsWeatherDataLogger/tree/main/electronics)
