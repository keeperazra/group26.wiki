## DHCP1:
LAN Network  
172.16.1.10  
Hostname = dhcp1-group26  
Sudo Account = group26/group26  
```bash
firewall-cmd --add-service=dhcp --permanent
firewall-cmd --add-port=519/tcp --add-port=519/upd --add-port=520/tcp --add-port=520/udp --add-port=7911/tcp --add-port=7911/udp --permanent
firewall-cmd --reload
```
Edit [/etc/dhcp/dhcpd.conf](https://github.com/keeperazra/group26/blob/master/dhcp1/dhcpd.conf) file.  

## DHCP2:
LAN Network  
172.16.1.11  
Hostname = dhcp2-group26  
Sudo Account = group26/group26  
```bash
firewall-cmd --add-service=dhcp --permanent
firewall-cmd --add-port=519/tcp --add-port=519/upd --add-port=520/tcp --add-port=520/udp --add-port=7911/tcp --add-port=7911/udp --permanent
firewall-cmd --reload
```
Edit [/etc/dhcp/dhcpd.conf](https://github.com/keeperazra/group26/blob/master/dhcp2/dhcpd.conf) file.

