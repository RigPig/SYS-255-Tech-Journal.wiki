Laid the foundation for future labs and environment changes by configuring a virtual firewall (PfSense - fw01) to separate our LAN from others and set up  my windows workstation (wks01) to communicate with the internet. 

1. Setting up PfSense

- configured the two network adapters for fw01, the WAN and LAN

- assigned IP addresses to the WAN and LAN interfaces

- set the WAN gateway and ensured wks01 was correctly configured on the LAN segment with a proper hostname

- set up a local admin account on wks01 for future use

2. PfSense GUI config

- setup the PfSense firewall so wks01 could access the internet
