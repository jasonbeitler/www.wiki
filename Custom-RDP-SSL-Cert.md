# What?
If  you have installed Windows server 2012 or 2016 and noticed you cannot easily change the RDP SSL cert, you are not alone. 

It seems MS has made this overly complex compared to older versions of the OS. Here is a quick fix. 

# Fix 
* Open Command Prompt (not PowerShell) and run as Admin
* Find which cert is being used, not necessary but good to know <BR>
     `wmic /namespace:\\root\cimv2\TerminalServices PATH Win32_TSGeneralSetting Get SSLCertificateSHA1Hash`
* Find the Sha1 thumbprint for the new cert. You can use certmgr.msc or mmc plugin
* Now run the following. <BR>
     `wmic /namespace:\\root\cimv2\TerminalServices PATH Win32_TSGeneralSetting Set SSLCertificateSHA1Hash="THUMBPRINT of new Cert“`

# Notes
You will want to make sure you add the common name (DNS Name) and IP to the cert so the connection will be trusted no matter how you connect. 

# Complaints
It is overly annoying you have to use command prompt not Powershell, when MS is trying to cram PowerShell down all our throats. 
