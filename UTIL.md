## UTIL:
172.16.1.15  
CentOS 7. group26  
Hostname = util-group26

Add the packages: realmd samba samba-common oddjob oddjob-mkhomedir sssd  
Then execute: `realm join --user=group26-adm@group26.local group26.local`  
Finally: `systemctl restart sssd`

Allow domain users in linux-admins group access to sudo by adding to /etc/sudoers:
```
%linux-admins@group26-local ALL=(ALL) ALL
```