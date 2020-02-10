# How to fix Apple ID login Errors

If you have restored a Time Machine backup and you are getting the error "unknown error" or "unknown authentication error" when trying to re-sync your Apple ID here is the fix. 

* sudo default delete MobileMeAccounts
* sudo rm -rfv ~/Library/Accounts
* sudo rm -rfv ~/Library/Application\ Support/iCloud
* Login to iCloud.com and delete the machine in question from Account Settings
* Reboot the machine
* Log back in to your Apple ID, this also means iMessages, FaceTime, etc.

What **DOES NOT WORK**

Apple Support will have you try one or all of the following. Be warned they do not work and changing your Apple ID password means you have to re-sync ALL devices. 

1. Reboot - does not do anything
2. Reset SCM - does not do anything
3. Reinstall macOS - does not do anything (note this is a reinstall from recovery, not format drive and reinstall so all your files / settings will stay).
4. Change Apple ID Password. 
5. Delete ~/Library/Application\ Support/iCloud - This is only part of what needs to be removed. Seem support didn't get the memo on how to actually fix this. 

I have only seen this issue on macOS 10.15 (Catalina) after a Time Machine restore. If you run into this on any other version let me know so I can update the notes. 