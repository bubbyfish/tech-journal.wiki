In this lab, I created a network that included a firewall (fw01-rose), an Active Directory server (ad01-rose), a workstation (wks01-rose), and a system for managing servers (mgmt01-rose). I started by configuring the firewall, which had two network adapters. One of the WAN and one for the LAN. After setting the addresses for each interface, I configured my workstation so that I could finish setting up the firewall. Next, I moved onto setting up the AD server. For this server, I used Windows Server Core, which I have not done before. Windows Server Core lacks a GUI. It wasn't too challenging since I was really only configuring it and installing Active Directory. I am sure I will experience some challenges once we move on to doing more complicated things. After this was done, I joined wks01-rose to the domain. Next, I configured mgmt01-rose and joined it to the domain. Mgmt01-rose is what I will be using to manage my servers, including ad01-rose. I set up two domain users rose.cowan and rose.cowan-adm. I also created a reverse lookup zone for my network. 

Some important things to remember:
* fw01-rose, 10.0.5.33 WAN, 10.0.5.2 LAN, is the firewall/gateway
* ad01-rose, 10.0.5.5, is the AD server
* wks01-rose, 10.0.5.100, is the workstation
* mgmt01-rose, 10.0.5.10, is the server manager
* rose.cowan-adm is the administrative user

***
 
Things I want to know more about:
* [[pfsense]] - I have used pfsense in many labs but have never taken the time to actually look into what it is.
* [[WAN vs. LAN]] - I have a basic understanding of WAN vs. LAN but I feel like I would like to brush up on my knowledge.
* [[Get-DnsServerResourceRecord]] - I'd like to understand this Powershell command more.