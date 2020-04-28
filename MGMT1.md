## MGMT1:
172.16.1.14  
Hostname = mgmt1-group26  
Download DNS tools and AD  
Set up DNS records for all servers  
Domain user = group26-adm
DFS share added as `\\group26.local\dfsshare\Profile` which mirrors onto `\\dfs1-group26\DFS` and `\\dfs2-group26\DFS`  
Regular share added at `\\mgmt1-group26\Resources`

<IMAGE MISSING>  
Value is `\\group26.local\dfsshare\Profiles\%USERNAME%`

<IMAGE MISSING>  
Value is `\\mgmt1-group26\Resources\abstract wallpaper.jpg`

<IMAGE MISSING>  
Enable firewall rules on to allow for RDP.

<IMAGE MISSING>
Allow RDP connections for users.

<IMAGE MISSING>
Require authentication for all RDP sessions.

In order to use Ansible on MGMT1, open Powershell and use the following commands:
```powershell
wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1
Unblock-File .\ansible.ps1
.\ansible.ps1 -Verbose
```