## # I am going to configure my windows server core server, which I recently configured to work as a remote file sharing server, to also be the DHCP server for the devices in my domain.
* In the Server Manager on my domain controller, I installed DHCP to FS01-kevin 
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/780df826-1ffb-43f2-bded-85097d7a5a95)
### ## # Troubleshooting issue: DHCP tool not showing up
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/d597ed48-f864-461b-a6cb-280b3054b787)
After installing the DHCP server in the server manager, there is no DHCP tool to let me set the scope of IPs. My workaround is going into the server itself and using powershell commands  to set the scopes. 

Setting the range of IPs:
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/32e09162-1f49-4664-9dea-cc7390fabd82)
Setting the DNS:
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/652daeeb-bd0a-4adf-81d1-2626f33f723b)
Setting the default gateway:
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/2e0d641b-1259-4a1f-937f-d95df1988784)
Going back to my workstation VM, I release and renew and I am now getting all my network info from my new DHCP server
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/932a3250-efdb-4f31-a974-f1963ff1c1c5)

I am reviewing my DHCP server install and I see I did not install the DHCP remote management tools. Maybe this could be the answer to my initial problem, as only being able to use power shell for future use of my server could be strenuous and a waste of time. 

![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/d9d1ae39-39e1-4d02-9fad-8b9b917629df)

Interesting, the DHCP tools are still not appearing. The DHCP server itself is working, but I have no remote management power right now. 

I have checked for any group policies that could be blocking the tool, and reinstalled the DHCP tools. I am going to take a break and do a full reinstall of the server soon.
