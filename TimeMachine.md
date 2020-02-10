# Time Machine Error "no backups found"

If you see the error "no backups found" or anything close to that here is what you can do.
* fresh install of macOS with a Temp user on the new machine / machine you want restore to.
* make a copy of the *.sparsebundle
* edit the com.apple.TimeMachine.MachineID.bckup file and remove the following

	`<key>VerificationDate</key>`

	`<date>2020-02-10T14:03:58Z</date>`

	`<key>VerificationExtendedSkip</key>`

	`<false/>`

* then change the integer to 0 
* mount the modified *.sparsebundle with Disk Utility
* start migration assistant 
* pick "From a Mac, Time Machine backup. or startup disk"
* you will then see the old machine name as an option to restore from. 
* when asked to replace current user, DO NOT. Remember you mounted the *.sparsebundle as the temp user. You can just delete the temp user after the restore is complete. 

# Time Machine getting stuck and will not complete a full backup? Here are some steps to fix this.

**Easy Way** 
(if it works)
* Disable Time Machine Backups
* Delete Backup location
* On the backup drive delete the *.sparsebundle
* On your local MBP delete the following
    * /Volume/Time Machine
    * /Volume/Time Machine Backups
    * /Volume/com.apple.TimeMachine.localsnapshots
* Reboot your MBP
* Reenable Time Machine
    * Be sure to encrypt
* Point back to TimeMachine backup drive
* Run backup

If that works great, if not things get a little annoying. The following is the long painful way. 

**Hardway**
* Disable Time Machine Backups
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
* Reenable Time Machine
    * Be sure to encrypt
* Point back to Time Machine backup drive
* Run backup
