# Installing SSH on Windows


Windows doesn't come with a built-in SSH client, so one needs to be installed. We suggest either downloading and installing [Putty](https://www.putty.org/) or activating the Windows Subsytem for Linux (WSL) to use the native SSH client contained therein.

## Installing PuTTY

* Download the [PuTTY installation software](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* Run the installer. Make a note of the directory in which PuTTY is installed. The default is `C:\Program Files\Putty`
* Once PuTTY is installed, you can use it to connect to the Raspberry Pi. In the dialog box that appears, type the IP address in the box named "Host Name (or IP address)". Click the "Open" button. When asked to login, use the credentials that you previously configured when setting up the Raspberry Pi. The terminal you log into will allow you to run commands on the Raspberry Pi. Type `exit` to close the connection and the terminal window.

## Installing WSL

* [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
* In a command prompt, run the command: `wsl`
* To connect to the Raspberry Pi, run the following in the WSL command window:

`> ssh <user name>@<ip address>`

