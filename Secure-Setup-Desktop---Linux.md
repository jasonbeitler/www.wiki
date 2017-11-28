### Preface

This is just a quick run down of how to setup a secure desktop and or laptop. I will be using Fedora as the example, however this should work with and Debian base build with some slight modifications to commands.

# Install

The first thing you will want is a fresh install using LUKS (or FDE). There are an overwhelming number of posts on how to do this. Keep in mind  you want to encrypt SWAP space too. 

After you have a  fresh install with LUKS enabled you will want to create a temp user. 

    $sudo adduser test
    $sudo usermod -G wheel test
    $sudo passwd test #set a temp password

Logout and login as the temp user (test).

## Side note
 We are going to setup and encrypted home directory, inside the LUKS drive. You might ask why? The simple answer is "because we can". This will mean you have a LUKS drive + personal data is encrypted with a separate key. If your laptop is stolen and or take (you know who I mean), they will need to crack multiple passwords before obtaining your data. Win win win... Anyway back to the show. 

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

Setup IPtables

    $sudo dnf -y install iptables-services
    $sudo systemctl disable firewalld
    $sudo systemctl enable iptables-services ip6tables-services

Now replace /etc/sysconfig/iptables with the following * change the DNS entries to what you use. If you are on a corporate laptop add the VPN DNS servers or you will be able access internal systems. * You will also need to change the NTP server to match iptables or change iptables. 

    #Drop anything we aren't explicitly allowing. All outbound traffic is okay
    *filter
    :INPUT DROP [0:0]
    :FORWARD DROP [0:0]
    :OUTPUT ACCEPT [0:0]
    :RH-Firewall-1-INPUT - [0:0]
    -A INPUT -j INPUT
    -A FORWARD -j INPUT
    -A INPUT -i lo -j ACCEPT
    -A INPUT -p icmp --icmp-type echo-reply -j ACCEPT
    -A INPUT -p icmp --icmp-type destination-unreachable -j ACCEPT
    -A INPUT -p icmp --icmp-type time-exceeded -j ACCEPT
    # Accept Pings
    -A RH-Firewall-1-INPUT -p icmp --icmp-type echo-request -j ACCEPT
    # Log anything on eth0 claiming it's from a local or non-routable network
    # If you're using one of these local networks, remove it from the list below
    -A INPUT -s 10.0.0.0/8 -j LOG --log-prefix "IP DROP SPOOF A: "
    -A INPUT -s 172.16.0.0/12 -j LOG --log-prefix "IP DROP SPOOF B: "
    -A INPUT -s 192.168.0.0/16 -j LOG --log-prefix "IP DROP SPOOF C: "
    -A INPUT -s 224.0.0.0/4 -j LOG --log-prefix "IP DROP MULTICAST D: "
    -A INPUT -s 240.0.0.0/5 -j LOG --log-prefix "IP DROP SPOOF E: "
    -A INPUT -d 127.0.0.0/8 -j LOG --log-prefix "IP DROP LOOPBACK: "
    # Accept any established connections
    -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
    # Accept ssh traffic. Restrict this to known ips if possible.
    #Log and drop everything else
    -A INPUT -j DROP
    -A INPUT -j REJECT --reject-with icmp-host-prohibited
    -A OUTPUT -s 84.200.69.80/32 -p udp -m udp --sport 53 -j ACCEPT
    -A OUTPUT -s 84.200.70.40/32 -p udp -m udp --sport 53 -j ACCEPT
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

Change NTP pool

    $sudo vim /etc/ntp.conf

Change pool something to the following

    pool time.apple.com iburst

This will match the iptables settings. 

Restrict root access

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

Systcl lockdown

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
    net.ipv6.ip_forward = 0
    net.ipv6.conf.all.send_redirects = 0
    net.ipv6.conf.default.send_redirects = 0
    net.ipv6.tcp_max_syn_backlog = 1280
    net.ipv6.icmp_echo_ignore_broadcasts = 1
    net.ipv6.conf.all.accept_source_route = 0
    net.ipv6.conf.all.accept_redirects = 0
    net.ipv6.conf.all.secure_redirects = 0
    net.ipv6.conf.all.log_martians = 1
    net.ipv6.conf.default.accept_source_route = 0
    net.ipv6.conf.default.accept_redirects = 0
    net.ipv6.conf.default.secure_redirects = 0
    net.ipv6.icmp_echo_ignore_broadcasts = 1
    net.ipv6.icmp_ignore_bogus_error_responses = 1
    net.ipv6.tcp_syncookies = 1
    net.ipv6.conf.all.rp_filter = 1
    net.ipv6.conf.default.rp_filter = 1
    net.ipv6.tcp_timestamps = 0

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

More to come stay tuned.  