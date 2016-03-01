## Disclaimer
* **You will be doing this at your own risk**
* You will need to “teach” your laptop at least one external USB Keyboard just incase something goes wrong with the built in Keyboard.
* You will need to keep in mind that when plugging in a USB Device, you will need to allow the install / add to trusted devices or it will not work.

##  All OS’s General Knowledge

* All OS’s have the ability to block USB Mass Storage devices relatively easy, but Mass Storage Devices are not a “HID”.
* You could completely disable USB ports on all OS’s but then you cannot use them when needed.  Well not easily anyway.
* Make damn sure you are running your machine as a non-privileged user.
  * This will of course prevent any payloads that require Admin Rights.
  * This will not prevent a payload that is pulling user info IE Home Directory, Browser Info, Wifi Settings, etc
* Make sure you lock your screen when you are away.
  * If your machine is locked the HID tries to write the payload to the password field.
  * In a domain environment it will just lock your account.

## Linux
This one is a little more in-depth and requires knowledge of CLI in Linux. This was tested on 
* Ubuntu 12.04 / 14.04 
* Debian 7 “Wheezy” / Debian 8 “Jessie”.

I did not test this on CentOS as I typically use CentOS for Servers and they are in a secure area. So much less worried about rouge USB devices.

I am going to use the method of deny all add trusted devices via UDEV. In theory you could allow any thing with the same vendor ID, but that could get sketchy.

* Get the idProduct from trusted devices.
  * The easiest way I found was to run tail on messages and plugin-trusted devices in one at a time.
    * `$tail –f /var/log/messages`
  * When you plugin a device you will see something like this.
    * `[231.717271] usb 2-1: New USB device found, idVendor=03eb, idProduct=2401`
  * Once you have collected all of your trusted devices idProduct you can move on to the next section.
* Now create a file in /etc/udev/rules.d/
  * `$vim /etc/udev/rules.d/nohid.rules`
* This part you can copy and paste into the file
  * `#By default, disable it. #ACTION=="add", SUBSYSTEMS=="usb", RUN+="/bin/sh -c 'echo 0 >/sys$DEVPATH/authorized'" ACTION=="add", SUBSYSTEMS=="usb", RUN+="/bin/sh -c 'for host in /sys/bus/usb/devices/usb*; do echo 0 > $host/authorized_default; done'"`
  * `#Enable hub devices. ACTION=="add", ATTR{bDeviceClass}=="09", RUN+="/bin/sh -c 'echo 1 >/sys$DEVPATH/authorized'"`
* Then add a comment #Trusted Devices and add this
  * `ACTION=="add", ATTR{idProduct}=="2401", RUN+="/bin/sh -c 'echo 1 >/sys$DEVPATH/authorized'"`
* Just change the idProduct to match your devices.
  * Note you will need a line for each trusted device.
* Once you have added all of your devices save and exit the file.
* Then make the file executable
  * `$sudo chmod +x /etc/udev/rules.d/nohid.rules`
* Reboot your machine and try to plugin a non trusted device while running tail on /var/log/messages