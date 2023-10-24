## By the end of this lab I now have a configured DHCP server for any client in my domain

- SSH'd into my centOS7 DHCP VM and installed DHCP services
- configured the DHCP services by editing the config file
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/ff2ff117-452c-4d20-8e1a-aa88013039f4)
- enabled the DHCP service and made it so it runs at boot
- made sure the firewall allowed DHCP requests
- On my wks01 VM I switched its networking to us dynamic addressing and boom DHCP is set up.

##  A deeper dive in DHCP packets
- After I added the lease times, I renewed for a new DHCP lease. We can see the added lease time here in wireshark under the packet details of the offer packet

![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/c43a82ac-8a09-464b-bf66-7f432845110f)
