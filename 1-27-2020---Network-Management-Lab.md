In this lab, I added SNMP services to my network, specifically on fw01-rose, web01-rose, and ad01-rose. I started by enabling SNMP services on pfsense. Next, I set up a new CentOS 7 linux server called nmon01-rose. I gave it an IP address of 10.0.5.11 on my LAN. After I configured the server, I tested SNMP on nmon01-rose. I used the command "snmpwalk -Os -c SYS265 -v2c fw01-rose system". I wasn't quite sure what that did but I will be researching that later. Once that was complete, I installed SNMPD, an SNMP server, on web01-rose. I created a new config file to replace the default one, then enabled and started the SNMPD service. I had to allow port 161/udp through the firewall for SNMPD. Next, I installed the SNMP Service feature on ad01-rose and the SNMP-Tools Remote Administration feature on mgmt01-rose. However, remote computer management didn't work due to firewall rules, so I had to change that using PowerShell and the command "Set-NetFirewallRule -DisplayGroup 'Remote Event Log Management' -Enabled True". After this, I was able to use remote computer management and adjust SNMP service properties. I tested SNMP further by performing a query from nmon01-rose to ad01-rose and capturing SNMP packets from nmon01-rose to web01-rose. Something about this lab that I found confusing (and which I suspect will clear up in the next week) is that I did not quite understand the purpose of nmon01-rose. It seems like we are completely managing SNMP from ad01-rose, so is the only purpose for nmon01-rose to send queries?

Some important things to note from this lab:
* nmon01-rose, 10.0.5.11
* SNMP Service feature now on ad01-rose


***
Things I want to learn more about:
* [[snmpwalk -Os -c SYS265 -v2c fw01-rose system]]
* [[SNMP]]
* [[MIBs]]