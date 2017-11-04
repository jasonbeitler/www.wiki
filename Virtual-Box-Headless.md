## Virtual Box Headless (Work in progress)

This will give you the proper run down on how to configure Virtual Box on a headless machine. I have seen many posts and they all miss parts and or don't cover SSL and worst of all tell you to disable SELinux / Firewall. That is just laziness. So enjoy.. 

# OS Setup
First you will need a minimal install of CentOS 7 x64. This can be on almost any physical hardware, but you will want to make sure you have enough CPU, RAM and DiskSpace to run VMs.

If you want to run x64 VMs you will need to check your proc.

     egrep '(vmx|svm)' --color=always /proc/cpuinfo

It will return some text and you will see "vmx" or "svm" highlighted. 
<BR>
<BR>
## Let's install some packages.

     sudo yum -y install vim iptables-services bash-completion net-tools SDL kernel-devel kernel-headers dkms httpd php php-gd php-pear php-soap htop unzip 
<BR>
You might need to logout and login for Bash-Completion to start working.
<BR>
<BR>
Now disable services / enable services

     sudo systemctl disable postfix.service firewall.service 

     sudo systemctl enable ip6tables.services iptables.services 
<BR>
<BR>
Setup iptables

     sudo vim /etc/sysconfig/ip6tables 

If you are not using IPv6 remove the line allowing port 22 and add the following line.

     -A FORWARD -j REJECT --reject-with icmp6-adm-prohibited 

     -A INPUT -j DROP

     COMMIT 
<BR>

Now let's setup IPv4 Tables

    sudo vim /etc/sysconfig/iptables

Add the following lines
    
    -A INPUT -s "trusted ip"/32 -m state --state NEW -m tcp -p tcp --dport 22 -j ACCEPT
    -A INPUT -s "trusted ip"/32 -m state --state NEW -m tcp -p tcp --dport 443 -j ACCEPT
    -A INPUT -s "trusted ip"/32 -m state --state NEW -m tcp -p tcp --dport 9000:9100 -j ACCEPT
    -A INPUT -j DROP
    COMMIT

Okay time to update and reboot to apply Kernels

    sudo yum -y update && reboot

