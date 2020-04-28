## DC1:
172.16.1.12  
Hostname = dc1-group26  
Admin Password: Ch@mpl@1n!20  
```powershell  
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools  
Install-ADDSForest -DomainName group26.local  
```
Follow prompts and restart  

## DC2:
172.16.1.13  
Hostname = dc2-group26  
```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```