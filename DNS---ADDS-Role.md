Configured the ad01 VM, or our Windows Server 2019 VM to provide domain name and active directory services to my environments network.

1. Server 2019 Configuration (ad01)  
- Adjusting ad01 network adapter settings
* IP Address: 10.0.5.5
* Netmask: 255.255.255.0
* Gateway: 10.0.5.2 (fw01)
* DNS: 10.0.5.2
* Timezone: UTC-5:00 Eastern Time (US & Canada)
* Computer name: ad01-kevin

2. ADDS Role Install, DNS Configuration
Installing Active Directory Domain Services
- Server Manager
- "Add Roles and Features" 
- "Active Directory Domain Services" 
- Created a forest in the domain "kevin.local", promoted the server to a domain controller
- encountered a DNS error from using a top-level domain
- Added DNS record for "fw.kevin.local" resolves to 10.0.5.2
- created reverse lookup zone to get hostname by IP 

3. Creating Domain Users, adding wks01 to Domain
- Made a domain admin account "kevin.botsaris-adm", added to Domain Admins group
- Made a standard privileged account "kevin.botsaris"
- Set wks01 DNS server to 10.0.5.5 
- Joined it to kevin.local domain with my newly created domain admin account login info 