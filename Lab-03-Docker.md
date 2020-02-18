# 2/12/20

This was our first adventure into Ubuntu 18.04, a new box called docker01 was created and we had to set it up and join it to our domain as all new machines have to do

### Network
`vim /etc/netplan/50-cloud-init.yaml`

[This is what mine looks like](https://github.com/Awesomehood/Tech_Journal/blob/master/network%20ubuntu)

### Users
The next part of the setup is users

`adduser william`

`usermod -aG sudo william`

### Hostname 
a lot quicker in ubuntu but not all in the same place like CentOS

`hostnamectl set-hostname docker01-william`

`reboot`

### Docker install
`sudo apt update`

`sudo apt install apt-transport-https ca-certificiates curl software-properties-common`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"`

`sudo apt update`

`apt-cache policy docker-ce`

`sudo apt install docker-ce`

### Test Docker

`sudo systemctl status docker`

`sudo usermod -aG docker desired_user`

`docker run hello-world`

### Docker & Networking
Docker is pretty big on containers and we can test this out by using this 

`docker run -d -P training/webapp python app.py`

This will start the container and then run it in the background, give it an ID and publish all the exposed ports to random 

Lets set up the networking settings with our firewall 

`firewall-cmd --zone=public --permanent --add-port=327698/tcp`

`firewall-cmd --reload`

### Wordpress with Docker

Create a directory for WordPress called my_wordpress with mkdir

`mkdir my_wordpress`

[this what my config file looks like](https://github.com/Awesomehood/Tech_Journal/blob/master/wordpress%20docker)

***
### Items of research

[Ubuntu](https://github.com/Awesomehood/Tech_Journal/wiki/Ubuntu)

[Docker](https://github.com/Awesomehood/Tech_Journal/wiki/Docker)

[container](https://github.com/Awesomehood/Tech_Journal/wiki/container)