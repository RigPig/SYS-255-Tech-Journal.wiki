This lab was by far the most difficult for me in terms of troubleshooting, but I finally felt something click, it was the first time I felt accomplished in my troubleshooting skills. In this lab I setup DCHP for my environment on my vm, dhcp01.kevin.local.

I also learned about the importance of SSH in this lab. I specifically worked with Putty to access my dhcp vm remotely from my ad vm. I edited the dhcp.conf file with vi, added my subnet mask, domain name, DNS and IP ranges. I got the dhcp up and running and configured the firewall to allow DHCP requests and learned some valuable commands. 

 
![image](https://user-images.githubusercontent.com/90580134/192378914-020186f5-55e3-42b8-a95f-a7db2038f22f.png)
 
I went into my windows work station and reconfigured my network to use my newly configured DHCP server. 

I opened Wireshark on my work station and captured the DHCP traffic. It was hard for me to grasp the basic operations of DHCP before seeing it hands on in this lab. Seeing the release of the DHCP packet and the subsequent discover, offer, request and acknowledgement packets solidified my knowledge.
![image](https://user-images.githubusercontent.com/90580134/192379887-305b9ae9-b0a6-4fd1-9ef2-78aa436c0b4d.png)

The discover packet asks for any available DHCP servers to respond through a discover message. The responding offer lets the client know that its DHCP server is available with network information (client IP, subnet, default gateway, DNS address, lease time DHCP server IP). The third packet is the client requesting the DHCP network configuration data. The fourth packet is the DHCP server giving the lease time, IP and all the DHCP configured information to the client to use. 
