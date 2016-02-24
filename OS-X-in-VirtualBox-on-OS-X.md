I have seen a ton of posts about this, but none of them have all the info. This can be annoying when you are trying to get this working. For those that have tried, it is not a very straight forward thing. Anyway this is pulled from about 10 different sites and some trail and error on my part. 

## Prerequisites
1. At least VirtualBox 5.0.10 <
2. A machine running OS X 10.9 <

## Building the ISO
For whatever reason VirtualBox does not understand .dmg, .cdr, .app as an ISO like VMware does. So you have to create an ISO from the Install.app from the App Store.<BR>
<BR>
1. Download OS X El Capitan (10.11) from the App Store<BR>
2. Open Terminal<BR>
3. `$hdiutil attach "/Applications/Install OS X El Capitan.app/Contents/SharedSupport/InstallESD.dmg" -noverify -nobrowse -mountpoint /Volumes/esd`<BR>
4. `$hdiutil create -o ElCapitan.cdr -size 7316m -layout SPUD -fs HFS+J`<BR>
5. `$hdiutil attach ElCapitan.cdr.dmg -noverify -nobrowse -mountpoint /Volumes/iso`<BR>
6. `$asr restore -source /Volumes/esd/BaseSystem.dmg -target /Volumes/iso -noprompt -noverify -erase`<BR>
7. `$rm /Volumes/OS\ X\ Base\ System/System/Installation/Packages`<BR>
8. `$cp -rp /Volumes/esd/Packages /Volumes/OS\ X\ Base\ System/System/Installation`<BR>
9. `$cp -rp /Volumes/esd/BaseSystem.chunklist /Volumes/OS\ X\ Base\ System/`<BR>
10. `$cp -rp /Volumes/esd/BaseSystem.dmg /Volumes/OS\ X\ Base\ System/`<BR>
11. `$hdiutil detach /Volumes/esd`<BR>
12. `$hdiutil detach /Volumes/OS\ X\ Base\ System`<BR>
13. `$hdiutil convert ElCapitan.cdr.dmg -format UDTO -o ElCapitan.iso`<BR>
14. `$mv ElCapitan.iso.cdr ElCapitan.iso`<BR>
<BR>
## VirtualBox Setting
* Launch VirtualBox<BR>
* Create a New VM<BR>
  * Type - Mac OS X
  * Version - Mac OS X 10.11 El Capitan (64-bit)
  * 4 GB Ram
  * Dynamic 60GB VDI
* Once that is done open settings
  * General > Advance > Shared Clipboard = Bidirectional
  * General > Advance > Drag 'n' Drop = Bidirectional
  * System > Chipset = PIX3
  * System > Processor = 2 CPU's
  * Display > Video Memory = 128MB
  * Storage = Attach "ElCapitan.iso" to Virtaul CDRom
* Launch the VM and follow the install steps
<BR>
<BR>
This should work on any version of OS X, but I have not tested it. Feel free to try and post updates if you like. 