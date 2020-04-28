### UTIL Application Deployment & Installation Through Ansible:
On MGMT2, in /ansible/inventory.txt, move util-group26 into its own sub-group named [util] above it like so:
```
dhcp1-group26
dhcp2-group26
fw1-group26
[util]
util-group26
```

Run a ping test to ensure it’s working correctly:
```bash
ansible util -m ping -i inventory.txt
```

Install nginx from galaxy:
```bash
ansible-galaxy install geerlingguy.nginx -p roles/
```

In the roles directory, create a file called nginx.yml, and add the following lines:
```yml
---
  - name: nginx SYS265
    hosts: util
    become: true
    vars:
      install_utilities: true
      firewalld_enable: true
    roles:
    - geerlingguy.nginx
```

Finally, execute the playbook using this command in the ansible directory:
```bash
ansible-playbook -i inventory.txt roles/nginx.yml
```

Now, we need to allow HTTP traffic into UTIL so that our workstations can access nginx. Head back to the roles directory and create a new file called http.yml, and add the following:
```yml
---
  - hosts: util
    become: true
    tasks:
    - name: Add HTTP service to firewall
      command: /bin/firewall-cmd --add-service=http --permanent
    - name: Reload
      command: /bin/firewall-cmd --reload
```

Execute the playbook again using this command in the ansible directory:
```bash
ansible-playbook -i inventory.txt roles/http.yml
```

Now, on either of the workstations, connect to UTIL and verify everything is working:  
![Browser connection from w1 verifying successful nginx deployment](https://github.com/keeperazra/group26/blob/master/images/w1nginx.PNG)

### Creating a user with password:
Creating the file user.yml:
```bash
mkpasswd --method=sha-512 >> user.yml 
```
This will give you the hash value of the password
```yml
---
  - name:
    hosts: util
    become: true
    tasks:
    - name: Creating a user
      user:
        name: jeff
        shell: /bin/bash
        password: "PASSWORD HASH"
```

Run the playbook with the following command:  
![Successful execution of the user.yml playbook](https://github.com/keeperazra/group26/blob/master/images/userplaybook.PNG)

### Installing tree package with yum:
Create the file yum.yml:
```yml
---
  - name:
    hosts: util
    become: true
    tasks:
    - name: Installing tree package
      yum:
        name: tree
        state: latest
```

Run the playbook with the following command:  
![Successful execution of the yum playbook](https://github.com/keeperazra/group26/blob/master/images/yumplaybook.PNG)

Playbook README link:
https://galaxy.ansible.com/geerlingguy/nginx

### Adding a Windows domain user using Ansible:
Update inventory.txt:
```
[linux]
dhcp1-group26
dhcp2-group26
fw1-group26
[util]
util-group26
[mgmt]
mgmt1-group26
[mgmt:vars]
ansible_user=group26-adm@group26.local
ansible_connection=winrm
ansible_winrm_server_cert_validation=ignore
ansible_winrm_transport=ntlm
ansible_winrm_port=5986
```

On MGMT2, navigate once more to the ~/ansible/roles directory and create a file called windows_user.yml with the following lines:
```yml
---
  - name: Windows Domain Control
    hosts: mgmt
    tasks:
    - name: Create domain user
      win_domain_user:
        name: jeff
        firstname: Jeff
        surname: Jeff
        password: PASSWORD
        state: present
        domain_username: group26.local\group26-adm
        domain_password: DOMAIN USER PASSWORD
```

Run the command using:
```bash
ansible-playbook -i inventory.txt roles/windows_user.yml --ask-pass
```

Check Domain Users on MGMT1 to ensure the user’s creation:  
![JEFF LIVES!](https://github.com/keeperazra/group26/blob/master/images/jefflives.PNG)
