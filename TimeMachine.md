TimeMachine getting stuck and will not complete a full backup? Here are some steps to fix this.

**Easy Way** 
(if it works)
* Disable TimeMachine Backups
* Delete Backup location
* On the backup drive delete the *.sparsebundle
* On your local MBP delete the following
    * /Volume/Time Machine
    * /Volume/Time Machine Backups
    * /Volume/com.apple.TimeMachine.localsnapshots
* Reboot your MBP
* Reenable TimeMachine
    * Be sure to encrypt
* Point back to TimeMachine backup drive
* Run backup

If that works great, if not things get a little annoying. The following is the long painful way. 

**Hardway**
* Disable TimeMachine Backups
* Delete Backup location
* On the backup drive delete the *.sparsebundle
* On your local MBP delete the following
    * /Volume/Time Machine
    * /Volume/Time Machine Backups
    * /Volume/com.apple.TimeMachine.localsnapshots
* Power off your MBP
* Boot to recovery mode
    * Boot holding Command + R or Command + Option + R on a Retina
* Reinstall macOS
    * DO NOT FORMAT THE DRIVE, if you do you will be doing a fresh install. If you just reinstall you will be fixing the issue.
* Reenable TimeMachine
    * Be sure to encrypt
* Point back to TimeMachine backup drive
* Run backup
