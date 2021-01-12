
If you need to close an install in the cloud or even locally, you can use rsync. It is pretty easy but there are some "got yous", so read carefully. If your machine hardware is dead, you will want to DD the install to new hardware. 

## Got yous
Where it will move the pip(3) apps over, they don't link right. So be sure you reinstall those. To make life easier, do the following.

1. Pull the list of installed apps via pip(3) on the original server.<BR>
    `$pip(3) list > installed_pip.txt ##note you might need to do this for both user and root`
2. Once the clone is done you can run the following.<BR>
    `$pip(3) install -r /path/to/installed_pip.txt ##note you might need to do this for both user and root`

## Clone install

1. Do a min install of the same OS you are trying to clone.
2. Update both to latest kernel / apps you are going to clone / etc. 
3. Be sure rsync is installed on both machines.
4. You can use sudo or the root account. Either way make sure you lock down ssh via iptables (or whatever Firewall you use)
5. On the machine you are cloning (IE the original) create a file named exclude.txt and add the following locations to exclude. 
     ### Debian variants<BR>
      /dev/*<BR>
      /etc/kernel/*<BR>
      /etc/apparmor.d/*<BR>
      /etc/manpath.cofig<BR>
      /etc/initramfs-tools/*<BR>
      /proc/*<BR>
      /boot/*<BR>
      /sys/*<BR>
      /tmp/*<BR>
      /run/*<BR>
      /mnt/*<BR>
      /media/*<BR>
      /lost+found<BR>
      /etc/fstab<BR>
      /etc/udev/rules.d/*<BR>
      /etc/network/*<BR>
      /lib/modprobe.d/*<BR>

    ### RHEL variants<BR>
     /boot<BR>
     /dev<BR>
     /tmp<BR>
     /sys<BR>
     /proc<BR>
     /backup<BR>
     /etc/fstab<BR>
     /etc/mtab<BR>
     /etc/mdadm.conf<BR>
     /etc/sysconfig/network*<BR>
6. On the original server run the following.<BR>
    `$sudo rsync -vPa -e 'ssh -o StrictHostKeyChecking=no' --exclude-from=/path/to/file/exclude.txt / username@new_machine_IP:/`<BR>
7. Once completed verify with a reboot 
8. Make sure all the apps still work 
9. Reinstall the pip(3) apps<BR>
    `$pip(3) install -r /path/to/installed_pip.txt ##note you might need to do this for both user and root`<BR>
10. If you are decommissioning the original server be sure you clean up iptbales (or whatever Firewall you use)

 


