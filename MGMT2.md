## MGMT2:
172.16.1.16  
Hostname = mgmt2-group26  
Ubuntu. group26  
/etc/resolv.conf always points to localhost because it is the wrong file. Run `ln -fs /run/systemd/resolve/resolv.conf /etc/resolv.conf`

Setting up Ansible:
```bash
sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install sshpass ansible -y
sudo apt-get install python-pip python-setuptools -y
sudo pip install wheel pywinrm pywinrm[kerberos]
```

Added user deployer

Edit /etc/sudoers.d/sys265
```
deployer ALL=(ALL) NOPASSWD: ALL
```

```bash
ssh-keygen -t rsa -b 2048 -C "key"
ssh-copy-id -i id_rsa.pub dhcp1@util-group26
ssh-copy-id -i id_rsa.pub dhcp2@util-group26
ssh-copy-id -i id_rsa.pub deployer@util-group26
```
It is now possible to invoke ssh deployer@server-name

```bash
mkdir -p ansible/roles

cd ansible
```

Create inventory.txt:

	[linux]
	dhcp1-group26
	dhcp2-group26
	util-group26
	fw1-group26
	[mgmt]
	mgmt1-group26
	[mgmt:vars]
	ansible_user=group26-adm@group26.local
	ansible_connection=winrm
	ansible_winrm_server_cert_validation=ignore
	ansible_winrm_transport=ntlm
	ansible_winrm_port=5986

Test the Linux hosts using this:
```bash
ansible linux -m ping -i inventory.txt
```

Test the Windows host using this:
```bash
ansible mgmt -i inventory.txt -m wind_ping --ask-pass
```