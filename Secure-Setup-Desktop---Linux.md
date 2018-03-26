### Preface

This is just a quick run down of how to setup a secure desktop and or laptop. I will be using Fedora as the example, however this should work with any Debian base build with some slight modifications to commands.

This is is a baseline for securely setting up a desktop and or laptop. There are still many things you can do to make it even more secure. However for most everyday uses this will be a good start. If you want more security you can look at compiling your own kernel with only drives needed, chroot-ing environments, etc. 

I used the Fedora Spin for LXDE for this walkthrough. LDXE is a very light weight GUI that can be customised to fit any needs. You can find the installer here [Fedora Spin LXDE](https://spins.fedoraproject.org/en/lxde/)

If you are not as familiar with Linux or just want to test this setup before you try on a live machine. Keep in mind you can always test in a VirtualMachine like [VirtualBox](https://www.virtualbox.org) 

# Install

The first thing you will want is a fresh install using LUKS (or FDE). There are an overwhelming number of posts on how to do this. Keep in mind  you want to encrypt SWAP space too. 

After you have a  fresh install with LUKS enabled you will want to create a temp user. 

    $sudo adduser test
    $sudo usermod -G wheel test
    $sudo passwd test #set a temp password

Logout and login as the temp user (test).

## Side note
 We are going to setup an encrypted home directory, inside the LUKS drive. You might ask why? The simple answer is "because we can". This will mean you have a LUKS drive + personal data is encrypted with a separate key. If your laptop is stolen and or take (you know who I mean), they will need to crack multiple passwords before obtaining your data. Win win win... Anyway back to the show. 

Now that you have logged in as the temp user (test) we need to install some things.

    $sudo dnf -y install ecryptfs-utils cryptsetup
    
Once that is done add your user to the correct groups.

    $sudo usermod -G ecryptfs username #not the test user

Now we move encrypt the home directory.

    $sudo ecryptfs-migrate-home -u username #not the test user

This might fail, in my tests it was 50/50. If it does fail just reboot and try again. Something about the modules don't load after the install, but a reboot will force it. 

Once you have the home directory moved / encrypted, you need to test it. 

    $su username
    $ecryptfs-unwrap-passphrase

You can backup the print out to Keepassx. 

Now logout of the test user and login as your username. Once you have verified you can login delete the unencrypted home directory and remove the test user. 

    $sudo rm -rfv /home/username.randomchars
    $sudo deluser test
    $sudo rm -rfv /home/test

Let's setup a Grub password now. This step is missed more offend than not and it really dumb. If you do not lock down grub any crazy person can modify it. This half way makes LUKS useless. Plus it is just one more middle finger to whoever took your laptop, you know who you are. 

    $grub2-setpassword

I would make this a very long secure password as it does drop the sha256 blob in /boot/grup/ and that bit is not encrypted. The longer the better.

# Locking down the OS

**DNSCrypt**

I am not going to go into grave detail here, there is already a very very nice installer for this. You can find it here [DNSCrypt Installer](https://github.com/simonclausen/dnscrypt-autoinstall) 

I will add I am using d0wn-is-ns1 and d0wn-is-ns2 for the resolvers and those are the trusted IPs for iptables below. 

**Setup IPtables**

    $sudo dnf -y install iptables-services
    $sudo systemctl disable firewalld
    $sudo systemctl enable iptables-services ip6tables-services

Now replace /etc/sysconfig/iptables with the following * change the DNS entries to what you use. If you are on a corporate laptop add the VPN DNS servers or you will not be able access internal systems. * You will also need to change the NTP server to match iptables or change iptables. 

    #Drop anything we aren't explicitly allowing.
    *filter
    :INPUT DROP [0:0]
    :FORWARD DROP [0:0]
    :OUTPUT ACCEPT [0:0]
    :INPUT - [0:0]
    -A INPUT -j INPUT
    -A FORWARD -j INPUT
    -A INPUT -i lo -j ACCEPT
    -A INPUT -p icmp --icmp-type echo-reply -j ACCEPT
    -A INPUT -p icmp --icmp-type destination-unreachable -j ACCEPT
    -A INPUT -p icmp --icmp-type time-exceeded -j ACCEPT
    # Drop Pings
    -A INPUT -p icmp --icmp-type echo-request -j DROP
    # If you're using one of these local networks, remove it from the list below
    -A INPUT -s 10.0.0.0/8 -j LOG --log-prefix "IP DROP SPOOF A: "
    -A INPUT -s 172.16.0.0/12 -j LOG --log-prefix "IP DROP SPOOF B: "
    -A INPUT -s 192.168.0.0/16 -j LOG --log-prefix "IP DROP SPOOF C: "
    -A INPUT -s 224.0.0.0/4 -j LOG --log-prefix "IP DROP MULTICAST D: "
    -A INPUT -s 240.0.0.0/5 -j LOG --log-prefix "IP DROP SPOOF E: "
    -A INPUT -d 127.0.0.0/8 -j LOG --log-prefix "IP DROP LOOPBACK: "
    # Accept any established connections
    -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
    #Drop everything else
    -A INPUT -p tcp -j DROP
    -A INPUT -p udp -j DROP
    -A INPUT -j REJECT --reject-with icmp-host-prohibited
    # DNS and NTP Lockdown
    -A OUTPUT -s 37.235.49.61/32 -p udp -m udp --sport 53 -j ACCEPT
    -A OUTPUT -s 93.95.226.165/32 -p udp -m udp --sport 53 -j ACCEPT
    -A OUTPUT -s 17.253.54.253/32 -p udp -m udp --sport 123 -j ACCEPT
    -A OUTPUT -s 17.253.54.125/32 -p udp -m udp --sport 123 -j ACCEPT
    -A OUTPUT -s 17.253.14.253/32 -p udp -m udp --sport 123 -j ACCEPT
    -A OUTPUT -s 17.253.14.125/32 -p udp -m udp --sport 123 -j ACCEPT
    -A OUTPUT -s 17.253.52.253/32 -p udp -m udp --sport 123 -j ACCEPT
    -A OUTPUT -p udp -m udp --sport 53 -j DROP
    -A OUTPUT -p udp -m udp --sport 123 -j DROP
    COMMIT

Now restart iptables to apply 

    $sudo systemctl restart iptables-services

On to IPv6 replace /etc/sysconfig/ip6tables with the following

    # sample configuration for ip6tables service
    # you can edit this manually or use system-config-firewall
    # please do not ask us to add additional ports/services to this default configuration
    *filter
    :INPUT ACCEPT [0:0]
    :FORWARD ACCEPT [0:0]
    :OUTPUT ACCEPT [0:0]
    -A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
    -A INPUT -p ipv6-icmp -j ACCEPT
    -A INPUT -i lo -j ACCEPT
    -A INPUT -d fe80::/64 -p udp -m udp --dport 546 -m state --state NEW -j ACCEPT
    -A INPUT -j REJECT --reject-with icmp6-adm-prohibited
    -A FORWARD -j REJECT --reject-with icmp6-adm-prohibited
    -A INPUT -j REJECT --reject-with icmp-host-prohibited
    -A INPUT -j DROP
    COMMIT

Restart ip6tables with out rebooting

    $sudo systemctl restart ip6tables-services

**Change NTP pool**

    $sudo vim /etc/ntp.conf

Change pool something to the following

    pool time.apple.com iburst

This will match the iptables settings. 

**Restrict root access**

    $sudo echo "tty1" > /etc/securetty
    $sudo chmod 700 /root

Restrict cron to root - * do not use this if you have user cron jobs *

    $sudo echo "Root Cron only Locking"
    $sudo touch /etc/cron.allow
    $sudo chmod 600 /etc/cron.allow
    $sudo awk -F: '{print $1}' /etc/passwd | grep -v root > /etc/cron.deny
    $sudo echo "AT Only"
    $sudo touch /etc/at.allow
    $sudo chmod 600 /etc/at.allow
    $sudo awk -F: '{print $1}' /etc/passwd | grep -v root > /etc/at.deny

If you will not be using Wifi * if you plan on using wifi do not run this *

     $sudo for i in $(find /lib/modules/`uname -r`/kernel/drivers/net/wireless -name "*.ko" -type f) ; do echo blacklist $i >> /etc/modprobe.d/blacklist-wireless ; done

**Systcl lockdown**

     $sudo vim /etc/sysctl.conf

Add the following

    net.ipv4.ip_forward = 0
    net.ipv4.conf.all.send_redirects = 0
    net.ipv4.conf.default.send_redirects = 0
    net.ipv4.tcp_max_syn_backlog = 1280
    net.ipv4.icmp_echo_ignore_broadcasts = 1
    net.ipv4.conf.all.accept_source_route = 0
    net.ipv4.conf.all.accept_redirects = 0
    net.ipv4.conf.all.secure_redirects = 0
    net.ipv4.conf.all.log_martians = 1
    net.ipv4.conf.default.accept_source_route = 0
    net.ipv4.conf.default.accept_redirects = 0
    net.ipv4.conf.default.secure_redirects = 0
    net.ipv4.icmp_echo_ignore_broadcasts = 1
    net.ipv4.icmp_ignore_bogus_error_responses = 1
    net.ipv4.tcp_syncookies = 1
    net.ipv4.conf.all.rp_filter = 1
    net.ipv4.conf.default.rp_filter = 1
    net.ipv4.tcp_timestamps = 0
    net.ipv6.conf.all.accept_ra = 0
    net.ipv6.conf.default.accept_ra = 0
    net.ipv6.conf.all.use_tempaddr = 2
    net.ipv6.conf.default.use_tempaddr = 2
    net.ipv6.route.gc_elasticity = 9
    net.ipv6.route.gc_interval = 30
    net.ipv6.route.gc_min_interval = 0
    net.ipv6.route.gc_min_interval_ms = 500
    net.ipv6.route.gc_thresh = 1024
    net.ipv6.route.gc_timeout = 60
    net.ipv6.route.max_size = 4096
    net.ipv6.route.min_adv_mss = 1220
    net.ipv6.route.mtu_expires = 600
    net.ipv6.ip6frag_high_thresh = 4194304
    net.ipv6.ip6frag_low_thresh = 3145728
    net.ipv6.ip6frag_secret_interval = 600
    net.ipv6.ip6frag_time = 60
    net.ipv6.flowlabel_consistency = 1
    net.ipv6.flowlabel_state_ranges = 1
    net.ipv6.icmp.ratelimit = 1000
    net.ipv6.conf.default.router_solicitations = 0
    net.ipv6.conf.default.accept_ra_rtr_pref = 0
    net.ipv6.conf.default.accept_ra_pinfo = 0
    net.ipv6.conf.default.accept_ra_defrtr = 0
    net.ipv6.conf.default.autoconf = 0
    net.ipv6.conf.default.dad_transmits = 0
    net.ipv6.conf.default.max_addresses = 1

To activate this with out a reboot.

    $sudo sysctl -p

Let's setup the login screen to hide users / block users.

    $sudo vim /etc/ldxe/lxdm.conf

Change the following

    ## if disable the user list control at greeter
    disable=1

    ## blacklist user
    black= guest

Also add any user you dont want to login under the block section. 

You can also change the login wallpaper here if you want. Be sure the wallpaper is NOT in your home dir of it will not work. Your home dir will not be decrypted until you login. 

    ## background of the greeter
    bg=/path/to/wallpaper.jpg/.png

**MacSpoofing**

This is something you will need to decide if you really want it. If you or your employer rely on Mac Filtering, this might not be the best option for you. However I will show you how to randomly change your MacAddress on boot and on the fly. 

Changing on reboots 

I am sure I will get some emails about this one, but I use NetworkManager. It works well enough and it allows you make this setting really easy. 

    Right Click the Network Manager on your dock and go to properties.
    Pick your Wifi and or Wired Connection and edit
    Under Ethernet change "Cloned MAC address = Random"

Done, now on every boot / change networks you will have a random MacAddress.

Okay now on the fly. This is helpful when you have to use those "free wifi" and then after X time they try to charge you. Most of those blacklist you by mac address, so you can just change you mac address and connect again. Shh don't tell them I told you this, they might be pissed. 

    $sudo dnf -y install macchanger
    $sudo ifdown wlan0 #or whatever your card is
    $sudo macchanger -r wlan0
    $sudo ifup wlan0


**Hosts File**

There is a pretty comprehensive tool for this, you can find details on how to set it up here [hosts setup](https://github.com/StevenBlack/hosts)

As I really am not a fan of having to manually update this, there are some steps to automate this.

    $vim ~/.update_Hosts.sh

Add the following

    #!/bin/bash

    cd /path/to/gitrepo
    git pull
    python updateHostsFile.py --auto --replace --ip 0.0.0.0 --extensions fakenrews #plus any other extensions you want to add

Save and exit the file, then run

    $chmod +x ~/.update_Hosts.sh

Now setup a cronjob for this

    $crontab -e 

Add the following - this will update the hosts file every 10 days @ 1000 hours

    00 10 1,10,20,30 * * /home/username/.update_Hosts.sh

Now we need to move the hosts file into place and clear the cache.

    $vim ~/.move_hosts.sh

Add the following

    #!/bin/bash
    
    cp /home/username/hosts/hosts /etc/hosts
    systemctl restart NetworkManager.service

Save and exit the file. The run the following

    $chmod +x move_hosts.sh

Now one more cron job

    $sudo crontab -e

Add the following

    30 10 1,10,20,30 * * /home/username/.move_hosts.sh

This will move the hosts file updated @ 1000 to the working hosts file @ 1030 and restart NetWork Manager to clear the cache. 

**Search Engine**

I know everyone loves Google, but I don't trust what they do with data collected. If you want a secure search engine look at [duckduckgo](https://duckduckgo.com) You can also set duckduckgo as the default search engine in just about every browser. 

Speaking of Browsers, I would also avoid Chrome / Chromium. Stick with FireFox. 

### VPN Service

You never want to use a free or public Wifi. They are full of nefarious individuals looking to steal just about anything they can. The best solution to this is to use a VPN. There are many of them you can pick up just duckduckgo VPN Services. If you really want to be secure you can roll your own. I will post something about this later on and update with a link. 
    
**OpenSnitch**

For those that have used Little Snitch on macOS you will know how amazing the tool is. Sadly there are not many options for Linux. You can always poke at iptables, but that could take to long. 

There is a very young tool named [OpenSnitch](https://github.com/evilsocket/opensnitch) I will warn it is very young and does require to run as root, plus there is not a way to start on boot. So use at your own risk, but do check back and see if they have fixed some of those issues. 

# Fun Tools

### Conky

Conky is a desktop monitor. It will watch just about anything you want on the system (Network, CPU, Ram, Weather, temperature, etc.). There are some very cool pre-built Conky [themes](https://duckduckgo.com/?q=conky+themes&t=osx&ia=web) and you can roll your own. I also posed one to get you started [conkyrc](https://github.com/jasonbeitler/conkyrc/tree/master)

Once you find what you want or have your own working you will want to start when you login. 

    $vim ~/.config/lxsession/LXDE/autostart

Then add the following

    @conky -c /path/to/conkyrc

Logout and log back in and Conky will be started.

I am sure I am missing something, but I will add new items as I find them / remember what I forgot. 