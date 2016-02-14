To install ArpOn on Linux just follow the simple directions below. If you are unsure of what ArpON is, please see this link [http://arpon.sourceforge.net](http://arpon.sourceforge.net)

1. `$sudo apt-get install arpon`
2. `$sudo vim /etc/default/arpon`
3. Uncomment SARPI or DARPI
   * SARPI - Static Arp
   * DARPI - Dynamic Arp
4. In the DAMEON_OPTS for the uncommented one, you will need to add your network connection
   * `-q -f -i eth0 /var/log/arpon/arpon.log -g -s`
     * if you do not add your eth or wlan it will just pound your CPU
5. Change the last line
   * RUN="no" to RUN="yes"
6. `$/etc/init.d/arpon start`

That is it, you are good to go. It will even start on reboots.