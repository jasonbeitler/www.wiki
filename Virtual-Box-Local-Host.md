I hear a lot of people complaining about Virtual Box. The biggest complaint I hear is "I cannot access my VM from my LocalHost like I can with VMware"

Well this is only kind of true. Yes you cannot access your VM from localhost by default, yes this is kind of dumb, but it is also a very easy fix. Plus Virtual Box is free. This means no more paying for VMware (Fusion / Workstation) and then having to upgrade ($$) every couple of years so it will still work with your OS. 

Full disclosure, I did use VMware Fusion for many years. Then OS X 10.11 dropped and Virtual Box 5.0 about the same time. Reading the change log for Virtual Box, they really did fix a lot of other small complaints I and most other people had. As I would've had to upgrade Fusion to work with 10.11 and their new SIP, I figured why not give Virtual Box a shot. 

# Virtual Box Pros 
1. It is Free
2. It is truly cross platform
   * No matter what OS you use this on, the settings are the same
3. You can export OVA / OVF
   * You have to pay extra for this on VMware 
4. You get CLI tools
   * I am a sucker for CLI
5. Did I mention it is Free?

# Virtual Box Cons
1. By default you cannot talk to your VM from LocalHost
2. As of writing this it does not support Retina
3. Running OS X in a VM on OS X is kind of a pain. 
   * Fusion it just works

# HostOnly Adapter Setup
1. Install [Virtual Box](https://www.virtualbox.org/wiki/Downloads) 
2. Make sure you also install the VirtualBox Extension Pack
3. Open the Preferences
4. Open Network Tab
5. Open HostOnly Tab
6. Add a new network
   * By default it will create 192.168.56.x network. I would change that mainly because I am not a fan of "default" settings.
7. When you create a new VM (or spin up an old one) make sure you add a second nic on HostOnly Adapter.
   * Most *nix machines will only configure 1 nic during install. If you dont catch it during the install, you will need to manually enable the second nic.

All in all Virtual Box is not bad. I have been using it for about 6-7 months now and cannot justify going back to VMware for 70-150$ every couple of years to upgrade. If the worst part is I have to add a second nic to each VM, then okay I can deal with that for Free.
