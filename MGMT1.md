## MGMT1:
172.16.1.14  
Hostname = mgmt1-group26  
Download DNS tools and AD  
Set up DNS records for all servers  
Domain user = group26-adm
DFS share added as `\\group26.local\dfsshare\Profile` which mirrors onto `\\dfs1-group26\DFS` and `\\dfs2-group26\DFS`  
Regular share added at `\\mgmt1-group26\Resources`

![Roaming user profiles config](https://github.com/keeperazra/group26/blob/master/images/roaming.PNG)  
Value is `\\group26.local\dfsshare\Profiles\%USERNAME%`

![Wallpaper config](https://github.com/keeperazra/group26/blob/master/images/wallpaper.PNG)  
Value is `\\mgmt1-group26\Resources\abstract wallpaper.jpg`

![Firewall rules](https://github.com/keeperazra/group26/blob/master/images/firewall.PNG)  
Enable firewall rules on to allow for RDP.

![RDP connection enabled](https://github.com/keeperazra/group26/blob/master/images/rdpcon.PNG)  
Allow RDP connections for users.

![RDP connections secured](https://github.com/keeperazra/group26/blob/master/images/rdpsec.PNG)  
Require authentication for all RDP sessions.

In order to use Ansible on MGMT1, open Powershell and use the following commands:
```powershell
wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1
Unblock-File .\ansible.ps1
.\ansible.ps1 -Verbose
```