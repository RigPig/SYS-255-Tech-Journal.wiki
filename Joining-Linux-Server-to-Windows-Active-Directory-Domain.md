The objective of this lab is to join my Linux server (which is running apache), "web01-kevin," to my Windows Active Directory domain, "kevin.local." By integrating my Linux server into the AD domain, I aim to consolidate account management and enhance security through centralized authentication.

Before I join my domain, I install a samba server package that is essential for domain integration and compatibility
"sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd"

I join my domain:
"sudo realm join --user=kevin.botsaris-adm@kevin.local kevin.local"
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/3a93e02a-e563-427a-a10d-60651f690edf)
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/6be6a2e7-bf9a-46e6-8a2a-65b377f546c7)
