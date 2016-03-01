## Disclaimer

* **You will be doing this at your own risk**
* You will need to “teach” your laptop at least one external USB Keyboard just incase something goes wrong with the built in Keyboard.
* You will need to keep in mind that when plugging in a USB Device, you will need to allow the install / add to trusted devices or it will not work.

##  All OS’s General Knowledge

* All OS’s have the ability to block USB Mass Storage devices relatively easy, but Mass Storage Devices are not a “HID”.
* You could completely disable USB ports on all OS’s but then you cannot use them when needed.  Well not easily anyway.
* Make damn sure you are running your machine as a non-privileged user.
  * This will of course prevent any payloads that require Admin Rights.
  * This **will not prevent** a payload that is pulling user info IE Home Directory, Browser Info, Wifi Settings, etc
* Make sure you lock your screen when you are away.
  * If your machine is locked the HID tries to write the payload to the password field.
  * In a domain environment it will just lock your account.

## Windows
This can be done very easily via GPO (either local or Domain)

* Run Group Policy Editor as Admin
* Navigate to Computer Configuration > Administrative Templates > System > Device Installation > Device Installation Restrictions
* From here you will edit a few settings
  * Allow administrators to overwrite Device Installation Restrictions Policy = Enabled
  * Prevent installation of devices using drivers that match these device setup class
    * First Click “Enable”
    * Then Click “Show”
    * Paste in this string
      * {4d36e96b-e325-11ce-bfc1-08002be10318}
    * If you have had a Malicious HID run on your machin, make sure you check “Also apply to matching devices that are already installed”
  * Then you can edit the “Display a custom message when installation is prevented by a policy setting”
    * This will help you remember why the keyboard is not working later.
  * Open PowerShell as Admin
  * Type gpupdate.exe
* Now before you forget, find a common keyboard (I used the Dell Keyboards we have at the office) plug it in and install.
  * This will “teach” your laptop that this keyboard is trusted. That way in the future if your internal keyboard dies you will still be able to use your machine with out imaging it.