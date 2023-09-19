 Added dhcp01 to the LAN segment, took snapshot and powered up CentOS

![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/7fc44685-018c-4dd8-b080-30b502f45c20)



Used nmtui to add IP, Gateway, pointed it towards the DNS server I set up last lab, pointed it towards my domain and changed the hostname
created a user under my name and gave superuser privileges with the command:
usermod -aG wheel kevin 
-aG is adding user to a group without removing it from any other groups 'a' and providing a new group for the user '-G'
'wheel' is the group name that the user is being added into. "wheel' grands superuser privs. 
- After I am networked I login to my privileged user and ping the systems in my network
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/54004c40-eece-406d-88ce-4a5a12190105)
