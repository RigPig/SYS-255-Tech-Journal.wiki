This lab reacquainted me with the Champlain online VM system, using two VMs on the cyber.local vcenter network, wks01 and fw01. In fw01, I configured a firewall from pfSense. I had to make sure that I had the WAN network adapter and LAN network adapter cabled in the settings of fw01 before doing anything. Further in fw01, I assigned interfaces and IPs to match how they are configured in VMware. I set the interface IP addresses and setup the pfSense firewall in wks01. By the end, I had successfully routed my VMs with WAN and LAN. 

After fw01 had been assigned the correct interfaces and IPs I was successfully connected to the pfSense firewall setup on wks01. 

There were lots of terms and commands I used in this lab that I had to reacquaint myself with. 

Tracert command - This was a cool command that I forgot about. When entered, ICMP packets are sent to whatever destination was specified in the command. The cmd lists each hop that the packet passes through as it is routed to its destination. 

I am still trying to wrap my head around how the upstream gateway plays its role in the WAN and LAN routed network. I have my LAN that connects to the pfSense firewall, as I inputted the LAN address into the firewall. The firewall was also assigned my WAN address so it knows where to go from there. It seems that the WAN uses the upstream gateway so it can connect to the cyber.local network through the firewall. 

I assigned static IP addresses for the system inferfaces, but what makes an IP static and how is it different from a dynamic IP address? A static IP address simply does not change overtime like a dynamic IP. This makes sense for this lab, as every time I try to access my VMs from home or campus I would have to always know the new address if it was dynamic. The IP being static is just easier for everyone involved. It also makes sense that DNS servers use static IP addresses. An IP that is changing regularly will mean the DNS has to keep up. 

There do seem to be security cons to using static IPs, as they can be easier to track. That doesn't seem like a problem now as I just setup a firewall, which can make tracking harder.
