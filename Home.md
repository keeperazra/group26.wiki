Welcome to the group26 wiki!

This is where all the documentation goes.

## DC1:
172.16.1.12  
powershell  
```
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools  
Install-ADDSForest -DomainName group26.local  
```
Follow prompts and restart

## DC2:
172.16.1.13

## DFS1:
172.16.1.17

## DFS2:
172.16.1.18

## DHCP1:
172.16.1.10

## DHCP2:
172.16.1.11

## FW1:
Network adapter 1: WAN = em0 = 10.0.17.26/24  
Network adapter 2: LAN = em1 = 172.16.1.2/24  
Upstream gateway = 10.0.17.2  
NO IPV6 OR DHCP OR HTTP

Set up everything else from w1:
Hostname: fw1-group26

## MGMT1:
172.16.1.14  
Admin Password  
Download DNS tools and AD  
Set up DNS records for all servers  
Domain user = group26-adm

## MGMT2:
172.16.1.16

## UTIL:
172.16.1.15

## W1:
Setting up w1:  
LAN Interface  
User added = groupadmin  
IP = 172.16.1.100  
Subnet = 255.255.255.0  
Default gateway = 172.16.1.2  
DNS = 172.16.1.2  
Hostname = w1-group26  

Setting up pfSense from w1:  
Browse to 172.16.1.2  
Login: admin/pfsense  
Hostname: fw1-group26  
Domain = group26.local  
Password changed

When Domain is set up on mgmt:  
Change DNS to = 172.16.1.12  
Alternate DNS = 172.16.1.13  

In the Inbound Firewall Rules, enable the rule:  
File and Printer Sharing (Echo Request - ICMPv4-In)  
This allows ping requests  

## W2:
LAN Interface  
IP = 172.16.1.101  
Subnet = 255.255.255.0  
Default Gateway = 172.16.1.2  
DNS = 172.16.1.12  
Alternate DNS = 172.16.1.13  

In the Inbound Firewall Rules, enable the rule:  
File and Printer Sharing (Echo Request - ICMPv4-In)  
This allows ping requests  