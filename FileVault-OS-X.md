# DO NOT USE THIS IF YOU HAVE A MACBOOK WITH A T2 CHIP

Seems Apple broke some basic functionality and I have yet to find time to sort out a work around. 


# FileVault: The Proper Way

## How It Works (Typical FileVault)

When you first install OS X you will need to open System Preferences > Security & Privacy > FileVault to enable it. It will give you a recovery key that you will need to keep – do not allow Apple to save a copy of this key. It will require you to reboot the system for it to take effect; make sure you do not let you machine sleep or turn off until the encryption is done.

Things I do not like about this process

It ties the encryption key to your user account (you can choose users that can unlock the machine). There are a couple issues with this:

* First, if your password is compromised; someone can not only login as you, but decrypt the entire drive.
* Second, you can setup a different user and only that user is allowed to decrypt the drive. This has its own issue, if you boot up the machine and decrypt with this user, it then boots to this users Desktop. This then requires you to logout of this user and login as yourself, making the boot process a pain in the ass.
Better Way to FileVault

This method works for all Versions of OS X running FileVault2.

## Method for new Machine

* When you get the machine boot to recovery (boot holding Command + R or Command + Option + R on a Retina)
* Choose Disk Utility
* Choose the HDD and Format it with Journaled + Encryption or APFS + Encryption (Choose a strong password at least 25 Char)
  * Note if your machine came with 10.11 or higher you might have to wipe the drive before you can encrypt the drive
* Once it has completed formatting the drive do a fresh install of the OS

What I do not like about this method

You do not get a recovery key for this method. So if you forget your boot password, you have lost the contents of your drive. (Well you could always brute force the password using crowbar) In reality you should not be setting a boot password that is too complicated for you to remember, but in a perfect world we would not have to worry about security.

## Method for cloning a machine

* Put new drive into the Mac
* Boot to recovery mode (boot holding Command + R)
* Choose Disk Utility
* Choose new blank drive and Format it with Journaled + Encryption or APFS + Encryption (Choose a strong at least 25 Char password)
* Once completed go back to Disk Utility
* When Disk Utility opens, you’ll want to select your source. This is the hard drive you want to clone and/or backup. After you have a source, select the Destination. This is the hard drive; you want to save the backup image to.
* Click Restore and you’ll end up with a perfect copy of your hard drive.

## Method for TM Restore

* Boot to recovery (boot holding Command + R)
* Open Disk Utility
* Wipe current install
* Wipe again this time using Journaled + Encryption or APFS + Encryption
* Reinstall OS X
* After install during setup, restore from TM Backup
* Once completed, be aware you will need to re-trust any custom Certs in KeyChain. 