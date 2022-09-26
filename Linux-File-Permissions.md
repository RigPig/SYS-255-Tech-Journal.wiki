This was an elucidating assignment when it comes to linux access control. I learned important commands to create groups, add group members and adjust read write and execute permissions for users and groups.

useradd 'name' - adds a user

passwd 'name' - this would add a password for anyone trying to log in as the specified user

groupadd - creates a group 

**read write and execute**

read -user can read contents of file, displayed as 'r'

write - user can read and modify file, displayed as 'w'

execute - user can execute file and view directory contents, displayed as 'x'

![image](https://user-images.githubusercontent.com/90580134/192373864-9295a267-72b2-4581-9909-dbeda6d04200.png)

In this image, the first three 'rwx' are permissions for the owner. the following three are for the group, and the last three are for all users. 
The first character is special. in this example, it is 'd' meaning directory. 

chmod - add or remove permissions from a file or directory 

signify if you are adding / removing permissions for user types owner/user with 'u', group 'g', or other 'o'. 

signify if adding, removing or specifically changing permissions with '-' remove permissions, '+' add permissions, or '=' change permissions to what i printed. 
