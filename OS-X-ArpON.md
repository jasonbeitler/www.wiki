### WAIT

It looks like Brew has moved this to boneyard due to version 3.0 being dropped and not yet compatable with OS X. Once they add it back to brew I will update this.

### End Wait

If you are unsure of what ArpON is, please see this link [http://arpon.sourceforge.net](http://arpon.sourceforge.net)

First we need to setup proper sleep function on your machine.
 1. `$sudo pmset -a destroyfvkeyonstandby 1 hibernatemode 25`
    * This just destroys your FileVault Key after 25 seconds of hibernation. This means when you wake your machine from sleep you have to auth your FDE password + Login.

Next we need to setup SleepWatcher so the Daemon will run after you wake your machine from sleep.

1. `$brew -v install sleepwatcher`
    * be sure to follow the on screen directions to setup it on reboots

2. Copy the below config to /Library/LaunchDaemons/org.sleep.arpon.plist<BR>
`<?xml version="1.0" encoding="UTF-8"?>`<BR>
`<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/ PropertyList-1.0.dtd"> `<BR>
`<plist version="1.0">`<BR>
`<dict>`<BR>
`<key>Label</key>`<BR>
`<string>wakestora</string>`<BR>
`<key>ProgramArguments</key>`<BR>
`<array>`<BR>
`<string>/usr/local/sbin/sleepwatcher</string>`<BR>
`<string>-V</string>`<BR>
`<string>-w /usr/local/arpon_startup</string>`<BR>
`</array>`<BR>
`<key>RunAtLoad</key>`<BR>
`<true/>`<BR>
`<key>KeepAlive</key>`<BR>
`<true/>`<BR>
`</dict>`<BR>
`</plist>`<BR>

Now we can setup ArpOn

1. `$brew install arpon`
2. Create file `$ vim /usr/local/arpon_startup`
   * Add this to the file you just created 
     * `/usr/local/sbin/arpon -f /var/log/arpon/arpon.log -g -i en1 -H -q`
   * If you want to know the args run `$sudo arpon -h`
     * Also note the above only protects wifi, if you are on cat5 then you will need to change en1 to en0
3. `$sudo chmod u+x /usr/local/arpon_startup`
4. Next copy the config below to /Library/LaunchDaemons/org.arpon.startup.plist<BR>
`<?xml version="1.0" encoding="UTF-8"?>`<BR>
`<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.   com/DTDs/PropertyList-1.0.dtd">`<BR>
`<plist version="1.0">`<BR>
`<dict>`
`<key>Label</key>             <string>org.arpon.startup</string>`<BR>
`<key>Disabled</key>          <false/>`<BR>
`<key>RunAtLoad</key>         <true/>`<BR>
`<key>KeepAlive</key>         <true/>`<BR>
`<key>LaunchOnlyOnce</key>    <true/>`<BR>
`<key>ProgramArguments</key>`<BR>
`<array>`<BR>
`<string>/usr/local/arpon_startup</string>`<BR>
`<string>restart</string>`<BR>
`</array>`<BR>
`</dict>`<BR>
`</plist>`<BR>
5. Once you have copied both SleepWatcher and ArpOn configs to the correct place run the following
   * `$sudo mkdir /var/log/arpon && sudo touch /var/log/arpon/arpon.log && sudo launchctl load /Library/LaunchDaemons/org.sleep.arpon.plist && sudo launchctl load /Library/LaunchDaemons/org.arpon.startup.plist`