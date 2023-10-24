###  Setup a Windows 2019 Server Core machine to act as a file server.
###  Connect to the new server FS01 from AD02 using RSAT and add File Services.

My file server is running on Windows Server Core, which is very minimalist with just a CLI. I networked it and joined it to my domain. 
On my AD server with Windows server manager I added FS01 and configured the file services 
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/2a20ec17-f448-40de-a4df-f3b5d5f1bc4d)

My goal is to create a remote drive that the Sales Users in my fake company can access. I created an OU structure in active directory with my sole employee, Alice, in the group. 

I created a share on the file server for Alice to be able to access Sales information. To remember for the future, there is a difference between a local and remote path to the sales share I am creating.

A "local path to a share" typically refers to a file or folder location on the local computer or server that is acting as the file server or host for the shared resource.

It points to a directory or file that resides on the same computer where the share is hosted. So this is the path on the FS01 server core.
A "remote path" refers to a file or folder location on a different computer or server that is accessible over a network. The path that Alice will use from her windows workstation. 

I  mapped the \\fs01-kevin\Sales share to a remote S: drive that only Alice in the Users-Sales group can access. 
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/6fc8763f-ee96-4e77-bf71-f92c2941c863)
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/90191ce2-2ea0-4932-b22e-1cc3264be041)
![image](https://github.com/RigPig/SYS-255-Tech-Journal/assets/90580134/f31cfc77-cbbd-440f-890b-d2523c310338)

