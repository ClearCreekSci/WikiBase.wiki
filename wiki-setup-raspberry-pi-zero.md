# Additional Requirements

Once you have purchased the items on the corresponding bill of materials for your project, you will need to install an operating system on the SD card and set some configuration options. You will need the following additional items to do so:


|Manufacturer|Model|Description|Quantity|Example|Notes|
|------------|-----|-----------|--------|-------|-----|
|Multiple|USB to Micro SD|Adapter to read Micro SD card using USB|1|https://www.newegg.com/wavlink-cr3002-2-in-1/p/0DS-00AV-00004|
|Multiple|HDMI to HDMI-mini|Adapter to connect a video monitor to the Raspberry Pi|1|https://www.microcenter.com/product/690852/raspberry-pi-mini-hdmi-male-to-hdmi-female-05-ft||
|Multiple|OTG Cable micro-USB|Adapter to connect a keyboard to the Raspberry Pi|1|https://www.microcenter.com/product/624026/inland-micro-usb-(type-b)-male-to-usb-20-(type-a)-female-slim-otg-adaptor-for-smartphone-or-tablet-6-in-black||


General instructions for setting up different versions Raspberry Pi can be found on the [official Raspberry Pi website](https://www.raspberrypi.com/documentation/computers/getting-started.html). You may find those instructions useful as you go through the Clear Creek Scientific specific instructions that follow.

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


# Installing  the Raspberry Pi operating system using a macOS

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




# Installing  the Raspberry Pi operating system using Debian, Ubuntu or other Debian derivatives

* [Download and install the Raspberry Pi Imager software](#download-and-install-the-raspberry-pi-imager-software) on your PC.
* Use the Imager software to [download, configure and install the correct Raspberry Pi operating system](#install-the-operating-system-on-the-micro-sd-card) on a micro SD card.
* Use the micro SD card to boot the Raspberry Pi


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


* [Using other Linux distro](wiki-howto-setup-raspberry-pi-zero-linux)
