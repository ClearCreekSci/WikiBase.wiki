
# Setting up the Raspberry Pi Zero

The Raspberry Pi requires some setup before it is able to be used for Clear Creek Scientific applications. You will need another computer to do this. General instructions for multiple types of Raspberry Pi can be found on the [official Raspberry Pi website](https://www.raspberrypi.com/documentation/computers/getting-started.html). You may find those instructions useful as you go through the specific instructions that follow:

Things you will need:

|Manufacturer|Model|Description|Quantity|Example|
|------------|-----|-----------|--------|-------|
|Raspberry Pi|Zero WH or Zero 2 WH|Single-board computer with wireless and headers|1|https://www.microcenter.com/product/502843/raspberry-pi-zero-wh-with-pre-soldered-headers|
|Raspberry Pi|12.5 W|Micro USB Power Supply (or equivalent)|1|https://www.raspberrypi.com/products/micro-usb-power-supply/|
|Multiple|Additional Monitor|PC Monitor with HDMI connector to attach to Raspberry Pi|1|https://www.microcenter.com/product/667603/acer-22cv1q-215-full-hd-(1920-x-1080)-100hz-led-monitor|
|Multiple|Additional keyboard|Wired PC keyboard to attach to Raspberry Pi|1|https://www.microcenter.com/product/690156/inland-ik-210-premium-keyboard|
|Multiple|USB A to USB Micro B|USB converter to connect Raspberry Pi to standard PC keyboard|1|https://www.microconnectors.com/usb-a-female-to-usb-micro-b-male-2-0-adapter-otg/|
|Multiple|USB to Micro SD|Adapter to read Micro SD card through USB|1|https://www.newegg.com/wavlink-cr3002-2-in-1/p/0DS-00AV-00004|


Perform the following steps:

* [Setup External Keyboard and Monitor](#setup-external-keyboard-and-monitor)
* [Install an Operating System on the SD Card](#install-an-operating-system-on-the-sd-card)
* [Plug in the Power Cord](#plug-in-the-power-cord)
* [Setup SSH Server](#setup-ssh-server-on-raspberry-pi)
* [Setup SSH Client](#setup-ssh-client-on-pc)



## Setup External Keyboard and Monitor

You will need a PC keyboard and monitor plus the optional adapters mentioned above to connect to the Raspberry Pi. Use the HDMI adapter to connect the mini-HDMI port on the Raspberry Pi Zero to the HDMI port on the PC monitor. Use the USB adapter to connect one of the USB micro B ports to the external keyboard monitor. The other USB micro B port will be used with the power adapter to power on the Raspberry Pi Zero.


## Install an Operating System on The SD Card

The first step is to install an operating system on the SD card so the Raspberry Pi has something to boot. Insert the micro SD card into the USB adapter and insert the USB adapter into a free USB slot on the computer.

### With Windows, Mac or Debian Linux on PC
* Download the [Raspberry Pi Imager application](https://www.raspberrypi.com/software/)
* Run the installer to install the application
* Run the application
* Select "Raspberry Pi Zero" for the Raspberry Pi Device
* Select "Raspberry Pi OS Lite (32-bit)" for the Operating System (you may have to look under "Raspberry Pi OS (other)"
* Select the inserted SD card for Storage
* Click "NEXT"
* Select "Edit Settings" when asked
* Choose a hostname for the Raspberry Pi. The name can't contain any punctuation or spaces, other than a hyphen '-'. This will be the name that shows up when searching for the Raspberry Pi with a Bluetooth scan. Make the name something you'll remember, like "weather-station".
* Choose a user name and password. We suggest using a strong password for security and storing the user name and password in a secure location in case you forget them and have to repeat the above steps.
* Configure the wireless LAN to match your local wifi settings, including the country code.
* If desired, set the other values
* Save your changes
* Click through the rest of the questions to write the new operating system to the SD card.

Once the operating system is written to the micro SD card, remove it from the PC and insert it into the Raspberry Pi.

### With other Linux or Unix on PC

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

Plug the power supply into the Raspberry Pi and wait for it to boot. You should see various startup messages. Once it is booted, you should see a text-based configuration menu pop up. Use the arrow keys and the enter key on the attached keyboard to choose select a keyboard layout. If you want something other than a UK-based keyboard, select "Other" and click through the desired options. Note that after clicking OK, you may have to wait a minute while the Raspberry Pi configures the keyboard.

After keyboard configuration, you should see a request for a user name. Enter your desired user name and select "Ok" to continue. You should then enter a password when asked. Verify the password when asked. We suggest using a strong password for security and storing the user name and password in a secure location in case you forget them and have to repeat the above steps.

You will then be prompted to enter the newly chosen credentials to login into the Raspberry Pi. Enter the credentials and then run the following command:

`sudo raspi-config`

You should see a text-based menu pop up. Use the arrow keys and the enter key on the attached keyboard to choose "System Options", then select "Wireless LAN". At the next prompt, choose the proper country and select "Ok". Enter the SSID of your home wifi access point and then the passphrase when asked. On selecting "Ok", you will return to the main menu.

Select "System Options" again, then select "Hostname". Follow the instructions given to enter a hostname. This will be the name that shows up when searching for the Raspberry Pi with a Bluetooth scan. Make the name something you'll remember, like "weather-station". On selecting "Ok", you will return to the main menu.

Scroll down and select "Advanced Options". From there, choose "Expand Filesystem". After some messages are displayed, you should see a dialog indicating that the root partition has been resized and the filesystem will be enlarged on the next boot.

Upon return to the main menu, select "Finish"

Answer "Yes" when asked if you would like to reboot.



## Setup SSH server on Raspberry Pi

If you haven't done so already, plug the power supply into the Raspberry Pi and wait for it to boot. You should see the Linux startup messages scrolling on the monitor. When the login prompt appears, enter the credentials you previously configured. Once you have logged in, run the following command:

`sudo raspi-config`

You should see a text-based menu pop up. Use the arrow keys and the enter key on the attached keyboard to choose "Interface Options", then select "SSH". Answer "Yes". Once the main menu has returned, arrow down to the "Finish" option and press enter.

Once you are back at the command prompt, you can verify that the ssh server is running by typing the following:

`> ps -e | grep ssh`

If you see a line similar to the following, the ssh server is running:

`964 ?       00:00:00 sshd`

As a last step, run the following command:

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

Make a note of the IP (inet) address under wlan0. In the example above, the IP address is `192.168.200.67`. Your address will most likely be different. You will need this address later when connecting to the Raspberry Pi with ssh.


_NOTE_
If you are not in the United Kingdom (UK) and you are surprised that some of the keys on the keyboard give you an unexpected value, do the following:
* run `sudo raspi-config` again.
* Select "Localisation Options"
* Select "Keyboard" (this may take some time)
* Select your keyboard model (Generic 101-key will almost always work)
* Select "Other" when asked fro a Keyboard layout
* Select your desired language/layout
* Select a sub-language/layout if it asks
* Click through the other options 
* When the main menu returns, select Finish


## Setup SSH client on PC

If you haven't already got SSH client software on the PC you are using to configure the Raspberry Pi, you will have to install it. How that is done depends on the operating system you use.

### With Windows on PC

Windows doesn't come with a built-in SSH client, so one needs to be installed. We suggest either downloading and installing [Putty](https://www.putty.org/) or activating the Windows Subsytem for Linux (WSL) to use the native SSH client contained therein.

#### Using PuTTY

* Download the [PuTTY installation software](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* Run the installer
* Once PuTTY is installed, you can connect to the Raspberry Pi by running the newly installed application. In the dialog box that appears, type the IP address in the box named "Host Name (or IP address)". Click the "Open" button. When asked to login, use the credentials that you previously configured. The terminal you log into will allow you to run commands on the Raspberry Pi. Type `exit` to close the connection and the terminal window.

#### Using WSL

* [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
* In a command prompt, run wsl
* To connect to the Raspberry Pi, run the following in the WSL command window:

`> ssh <user name>@<ip address>`

where `<user name>` is the user name you previously chose, and `<ip address>` is the ip address you noted above.
The Raspberry Pi will ask for your password. Once you successfully log in, the commands you type will run on the Raspberry Pi. Type `exit` to return to the WSL prompt on the Windows computer.

### With Linux on PC

Most Linux distributions come with an ssh client already installed. Run the following command to connect to the 
Raspberry Pi:

`> ssh <user name>@<ip address>`

where `<user name>` is the user name you previously chose, and `<ip address>` is the ip address you noted above.

If ssh is not installed, consult the documentation for your distribution for instructions on setting up ssh.

# Conclusion

Congratulations! Your Raspberry Pi is now ready to install the Clear Creek Scientific software of your choice.

