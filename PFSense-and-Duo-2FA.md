# Preface

I will start by saying, I am 99% sure some of this will break on a major upgrade of PFSense. So far the point releases have been fine. Fear not I will note which sections so you can fix easily later. I will also update this post in the event it does not break on a major release. 

Now on with the show. 

### Assumptions

For this I will assume you already have PFSense setup, some kind of LDAP (MS AD, FreeIPA, etc), a minimal Linux and or Windows Duo Proxy server setup and a Duo account. At some point I might post about my full setup, but this is just to get Duo working for both Web UI and ssh on PFSense. 

## PFSense Web UI Duo 2FA

First we need to setup the LDAP Proxy from Duo. The basic setup from Duo can be found [here](https://duo.com/docs/authproxy_reference). Once you have the proxy in place, ports allowed, etc you can configure the proxy auth. Mine is on Linux, the edit commands will be slightly different for Windows. 

    $sudo vim /opt/duoauthproxy/conf/authproxy.cfg 

Remove the default info and add the following

    [ad_client]
    host=AD Server
    service_account_username=service account
    service_account_password=service account password
    search_dn=dc=your domain,dc=com,net,local
    security_group_dn=CN=Security Group,DC=your domain,DC=com,netlocal

    [ldap_server_auto]
    api_host=your API Key
    ikey=your IKey
    skey=your SKey
    failmode=safe
    prompt_format=short
    transport=starttls
    ssl_ca_certs_file=conf\your_doamin_ca.pem
    ad_client=ad_client

Then we can restart the Duo Proxy with

    $sudo systemctl restart duoauthproxy.service
    $sudo systemctl status duoauthproxy.service

If you see something like

    Active: active (running)

You are good, if not make sure your info in the authporxy.cfg is correct. Once you have the service running you can move on to PFSense. 

Login to your PFSense Firewall with the admin account, for added bonus you **should not** have the default admin account active. You should create a "break glass" account and disable admin. The "break glass" creds are for when LDAP is down and will bypass Duo. Therefore you should give it a very very long password and keep it safe. The minimum amount of people should have this password and you should have your SIEM alert you in real time when this account is used. 

Anyway I digress, login to PFSense

    System > User Manager > Authentication Servers

    + Add

    Descriptive Name - Name it something
    Type - LDAP
    Hostname or IP Address - Your Duo LDAP Proxy
    Port - 636 (we used TLS in the Auth Proxy, if you did not use 389)
    Search Scope - Entire Tree
    Base DN - your domain,dc=com,net,local
    Authentication Containers - OU=Security Group,DC=your domain,DC=com,netlocal
    Bind Credentials - service account / password (same as Duo Proxy config)
    
You can leave the rest as the default. Next hit Save 

Then to test, back on the Duo Proxy machine 

     $sudo tail -f /opt/duoauthproxy/log/authproxy.log

That will just tell you if you are getting errors between Duo Proxy and AD. 

On PFSense

    Diagnostics > Authentication
    Authentication Server - LDAP
    Username - AD User
    Password - AD User password

You should get an auto push to your phone for Duo so you can approve the login. If not look at the tail log on the Duo Proxy server for errors.

**Note** This method will always send a push notification to your trusted Duo device and only the first trusted device. You should be able to use the out of band option with password, duo code. This of course assumes you don't have a comma in your password. That one threw me for a loop for about 10 minutes. I generate all passwords with pwgen and save in KeePassX. So I never really see the password and didn't realise there was a comma in there. Learn from my mistake and check before you try. 

Now back to PFSense to create the group, if you skip this step your LDAP users will never be able to login. 

    System > User Manager > Groups

    + ADD

    Group Name - The same name of your AD Group
    Scope - Remote
    Group Membership - admin
    Assigned Privileges - if they are admins you have to add "WebCfg - All pages".
    Save

The group membership you can change to whatever you like. Mine is admin because this will be my "everyday use admin account". You can also setup user for readonly, just specific sections of PFSense, etc.

Next comes the Authentication setup.

     System > User Manager > Settings
     Session Timeout - 300 seconds (you can make this longer if you like)
     Authentication Server - LDAP
     Auth Refresh Time - I left this blank see below.

Auth Refresh time - I only left this blank because of the auto push notification. If I have locked my screen and walk way from my computer, I might not see the push and it will lock my AD and or Duo account. You can adjust how you like.     

All that is left is to logout of you admin account and try to auth with an LDAP user. At this point you have tested it a few times so it should work. If not refer to the tail on the auth proxy for errors. 


# Heads up

Anything from here down has to be redone on updates. I just upgraded from 2.4.2 to 2.4.3 and all of this stopped working. That is overly annoying and I will look into finding a better way to do this. 

## PFSense and Duo for SSH

This section is a bit of a pain and does require some knowledge of *nix CLI. 

**Note** Before you begin, if you have ssh keys enabled make sure you upload LDAP users ssh keys.

To start PFSense does not have all the FreeBSD repos enabled so we have to enable them to install Duo_Unix. So first we will ssh to the machine.

    $ssh username@firewall_name

Now we edit a couple files

    $sudo vim /usr/local/etc/pkg/repos/pfSense.conf

And Change

    FreeBSD: { enabled: no }

To

    FreeBSD: { enabled: yes }

Next we edit

    $sudo vim /usr/local/etc/pkg/repos/FreeBSD.conf

And Change

    FreeBSD: { enabled: no  }

To

    FreeBSD: { enabled: yes  }

Last one

    $sudo vim /etc/pkg/FreeBSD.conf

And Change

    enabled: no

To 

    enabled: yes

Now as of writing this Duo in the repos was 1.10.1 so do the following

    $pkg search duo

You will see something like this

    duo-X.X.X                     Duo unix integration package

Then install

    $sudo pkg install duo-X.X.X

Now we need to edit the Duo login config file.

    $sudo vim /etc/usr/local/etc/login_duo.conf

It will look something like this

    [duo]
    ; Duo integration key
    ikey =  
    ; Duo secret key
    skey = 
    ; Duo API host
    host = 
    ; Send command for Duo Push authentication
    ;pushinfo = yes

Add your ikey, skey, host info and also add the following to the end of the file.

     failmode = secure

This will prevent ssh if there is no internet. If this is not acceptable to you, you can skip that.Save and exit that file, we are good there.

## This part will more than likely need to be redone after a major release, again point releases have been fine so far.

Typically you would just edit /etc/ssh/sshd_config and be on your way. However PFSense auto generates the sshd_config file on boot. So you have to modify that file so this change will keep on reboots. **Note** I am using the Duo_Login method here as the pam option just gave me too much grief. Mostly because the LDAP users are not local users on the machine. 

So we edit a file. 

    $sudo vim + 93 /etc/sshd

It should look something like this

     $sshconf .= "UsePAM no\n";

We need to add the following just after than line

    $sshconf .= "ForceCommand /usr/local/sbin/login_duo\n";

While you are there change the following line too (roughly line 86)

    $sshconf .= "PermitRootLogin yes\n";

To

    $sshconf .= "PermitRootLogin no\n"; 

Save and exit the file.

For some reason the /etc/rc.d/sshd restart keeps giving me issues, so you can just restart sshd via the Web UI or by rebooting the entire server. 