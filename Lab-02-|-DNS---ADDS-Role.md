The lectures and videos about how DNS and the Active Directory System Work, and thus work with each other, has been something hard to grasp until I finished this lab. Going in, I knew the technical jargon of how DNS worked, but they pieces still didn't really fit. Configuring the DNS Server and active directory gave me some insight into what a system administrator would be doing with users that require different permissions. 

1. First thing to do is setup the account the windows VM will be using and giving it an administrator password. 

2. First logging onto the active directory VM, I made sure I had the right adapter on and configured it, setting the IP, gateway, DNS addresses. Good, now I have internet access. 

Step 1 and 2 ensured that I now have a set hostname and connection to the outside world.

Now I can start installing the ADDS. I really enjoyed doing this because it gave me visuals of the hierarchy that DNS goes through via forward lookup zones with a domain name, and reverse lookup zones with an IP. 

This part went pretty smoothly, just setting up the ADDS in the Microsoft server manager. It is a nice tool to have with windows OS. It just makes me think how hard this would be to do on any sort of Linux. 

I configured the server, made a domain admin named kevin.local, rebooted and now am logging in as a domain admin. I just made the credentials in the active directory I setup in the previous step. 

I added my other two VMs, fw01 and wks01, into the active directory and I can now ping them with domain name or IP. By the end, I had configured my DNS and ADDS with all my VMs in it. 

The biggest problem I ran into this lab was that I had set the wrong DNS address to my adapter, so I couldn't add my workstation VM to the directory. 
After troubleshooting on the internet with many articles dancing around the issue, a classmate elucidated the problem to me. 

Terms I had to lookup:

Forest - The domain forest is sort of the overarching container of all computers, users, domains and IPs in the directory. When I talk about how it is hard to grasp concepts just through lecture videos and lectures, this is what I mean. I wouldn't really be able to understand what a domain forest is if I was just told the definition, but since I have everything I did in this lab to connect the dots, it makes complete sense. 

I think this image also helped me understand it too. 

![image](https://user-images.githubusercontent.com/90580134/189730359-18a36e16-fe71-4762-a26b-0df227c0d2e3.png)

(image source via link: https://study.com/academy/lesson/forests-in-windows-server-active-directory-definition-purpose.html)

nslookup command - I knew what this command does but I wanted to know exactly how it worked. It is the best command for troubleshooting DNS issues and if it was my go to for the problem I described earlier with the DNS address, I would have saved myself hours. 



