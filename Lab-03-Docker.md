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

`sudo usermod -aG docker desired_user`

`docker run hello-world`

