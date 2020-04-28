## Docker:
Hostname = docker-group26  
LAN Interface  
IP = 172.16.1.5  
Subnet = 255.255.255.0  
Default Gateway = 172.16.1.2  
DNS = 172.16.1.12  
Domain = group26.local

### Setting up docker:
```bash
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
sudo apt update
apt-cache policy docker-ce
sudo apt install docker-ce
sudo systemctl status docker
```

### Installing MediaWiki on Docker:
```bash
sudo docker container run -d --name mediawiki -p 8080:80 mediawiki
sudo docker network create mediawikisudo docker network connect mediawiki mediawiki
sudo apt install firewalld
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
```