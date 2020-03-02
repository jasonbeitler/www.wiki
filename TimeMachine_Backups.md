# The Why
There are a few reasons. First, Apple is doing away with AFP, or so that they say and have been for a while. Second , I don't like having to plugin a drive to my laptop to do Time Machine backups. Third, I really don't like using my Router for more than a Router. 

# The How
I am using Samba, even though I am not a fan. There is a way to do this via NFS but I am running it on a Raspberry Pi 4 with an attached USB drive I got from work. Didn't really want to mix personal and work on my NAS. 

So get a Raspberry Pi, does not matter what kind or what OS you are using as long as Samba 4.8.0 or higher is in the repos. If it is not you will get to play the compile smb game and no one wants that.. trust. 

Make sure the drive mounts on boot and is formatted to your favourite Linux file system.

1. Install Samba (again 4.8.0 or higher)

2. Add a local user give it a strong password
`adduser --shell /bin/false username`

3. Now add a smb users, make sure it is the same user and password as above.
`smbpassword -a username`

4. Create directory on the drive you want to share
`mkdir /media/mountname/timemachine`

5. Fix permissions
`chown -R username:username /media/mountname/timemachine && chmod -R 777 /media/mountname/timemachine`

6. Edit the smb file with your editor of choice, I use vim
`vim /etc/samba/smb.conf`

7. Now we need to comment out some stuff and add some stuff.

   7.1 On or about line 29 change the WORKGROUP name if you want.

   7.2 On or about line 165 `usershare allow guest = no` if it says yes change it

   7.3 On or about line 170,172 add a `#` in front of both [homes] and browsable

   7.4 On or about line 213 add a `#` in front of all the printers section

   7.5 On or about line 224 add a `#` in front of all the print$ section

8. Now scroll all the way to the bottom and add 

   
       [timemachine]
       comment = Time Machine
       path = /media/mountname/timemachine
       browseable = yes
       writeable = yes
       create mask = 0600
       directory mask = 0700
       spotlight = yes
       vfs objects = catia fruit streams_xattr
       fruit:aapl = yes
       fruit:time machine = yes


9. Save and exit the file.

10. If Time Machine will not see the new destination try
`sudo tmutil setdestination 'smb://smbuser:smbpasswd@IPAddress/timemachine'`

11. I would only allow your machine to see the smb shares as there is always some stupid vulnerability with Samba. To achieve this add something like this to your iptables
`-A INPUT -s MacBookProIP/32 -p tcp -m tcp --dport 445 -j ACCEPT`

You can also add as many shares as you want just add new entries in the smb.conf file. 



