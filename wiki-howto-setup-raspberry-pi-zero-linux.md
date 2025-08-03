# Setting up the Raspberry Pi Zero using a non-Debian derived Linux distro

Things you will need:

|Manufacturer|Model|Description|Quantity|Example|
|------------|-----|-----------|--------|-------|
|Raspberry Pi|Zero WH or Zero 2 WH|Single-board computer with wireless and headers|1|https://www.microcenter.com/product/502843/raspberry-pi-zero-wh-with-pre-soldered-headers|
|Raspberry Pi|12.5 W|Micro USB Power Supply (or equivalent)|1|https://www.raspberrypi.com/products/micro-usb-power-supply/|
|Multiple|At least 32 GB|Micro-SD card|1|https://www.microcenter.com/product/675340/sandisk-32gb-ultra-sdxc-class-10-u1-flash-memory-card|
|Multiple|Additional Monitor|PC Monitor with HDMI connector to attach to Raspberry Pi|1|https://www.microcenter.com/product/667603/acer-22cv1q-215-full-hd-(1920-x-1080)-100hz-led-monitor|
|Multiple|HDMI to mini HDMI adapter|Video cable to attach to Raspberry PI|1|https://www.microcenter.com/product/623708/hdmi-female-to-mini-hdmi-male-video-adapter-10-in-black|
|Multiple|Additional keyboard|Wired PC keyboard to attach to Raspberry Pi|1|https://www.microcenter.com/product/690156/inland-ik-210-premium-keyboard|
|Multiple|USB A to USB Micro B|USB converter to connect Raspberry Pi to standard PC keyboard|1|https://www.microconnectors.com/usb-a-female-to-usb-micro-b-male-2-0-adapter-otg/|
|Multiple|USB to Micro SD|Adapter to read Micro SD card using USB|1|https://www.newegg.com/wavlink-cr3002-2-in-1/p/0DS-00AV-00004|


Insert the micro SD card into the USB adapter and insert the USB adapter into a free USB slot on the Linux computer.

Run the `dmesg` command to see to which device the sd card is assigned. Some distributions require you to run dmesg as root. You should see something similar to the following:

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

The above lines indicate that the micro SD card is assigned to `/dev/sdg`. Your SD card may be assigned to a different device name

Download the [Raspberry Pi OS Lite 32-bit](https://www.raspberrypi.com/software/operating-systems/) image from the Raspberry Pi web site.

If the image name ends with `.xz`, decompress the image with the following command:

`xz -d <image file name>`

If xz is not installed in your distribution, or the image was compressed using a different format than xz, you will need to read your distribution documentation to see how to decompress the image.

Run the command `mount` and look through the output to see if the device to which your SD card was assigned is listed. New cards, without an operating system, should not show up in the list. If you do see your SD card in the list, unmount it using the following command:

`umount <device name>`

where `<device name>` is `/dev/` followed by the name you observed when running dmesg.

From the directory to which you downloaded the Raspberry Pi image, run the following command to copy the image to the micro SD card:

`sudo dd if=<decompressed image file name> of=<device name> status=progress`

where `<decompressed image file name>` is the name of the file you downloaded and decompressed and `<device name>` is `/dev/` followed by the name you observed when running dmesg.

Once the operating system is written to the micro SD card, remove it from the PC and insert it into the Raspberry Pi.

Use the HDMI adapter to connect the mini-HDMI port on the Raspberry Pi Zero to the HDMI port on the extra PC monitor. Use the USB adapter to connect one of the USB micro B ports to the extra keyboard. The other USB micro B port will be used with the power adapter to power on the Raspberry Pi Zero.

Plug the power supply into the Raspberry Pi and wait for it to boot. You should see various startup messages. Once it is booted, you should see a text-based configuration menu pop up. Use the arrow keys and the enter key on the attached keyboard to choose select a keyboard layout. If you want something other than a UK-based keyboard, select "Other" and click through the desired options. Note that after clicking OK, you may have to wait a minute while the Raspberry Pi configures the keyboard.

After keyboard configuration, you should see a request for a user name. Enter your desired user name and select "Ok" to continue. You should then enter a password when asked. Verify the password when asked. We suggest using a strong password for security and storing the user name and password in a secure location in case you forget them and have to repeat the above steps.

You will then be prompted to enter the newly chosen credentials to login into the Raspberry Pi. Enter the credentials and then run the following command:

`sudo raspi-config`

You should see a text-based menu pop up.

Use the arrow keys and the enter key on the attached keyboard to choose "System Options", then select "Wireless LAN". At the next prompt, choose the proper country and select "Ok". Enter the SSID of your home wifi access point and then the passphrase when asked. On selecting "Ok", you will return to the main menu.

Select "System Options" again, then select "Hostname". Follow the instructions given to enter a hostname. This will be the name that shows up when searching for the Raspberry Pi with a Bluetooth scan. Make the name something you'll remember, like "weather-station". On selecting "Ok", you will return to the main menu.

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


