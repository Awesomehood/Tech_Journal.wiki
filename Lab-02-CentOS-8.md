# 2/09/20

## CentOS 8 Setup
**User setup**

`adduser william`

`passwd nottellingyouthat`

`usermod -aG wheel william`


**Use nmtui**

IP = `10.0.5.123`

Gateway = `10.0.5.2`

DNS = `10.0.5.5`

Domain = `william.local`

Hostname = `test-william`

`vi /etc/ssh/sshd_config` --> `PermitRootLogin no`

## NMCLI
Same function as nmtui but less blue and gui

`nmcli con mod ens192 ipv4.addresses 10.0.5.234` (don't forget to update DNS records)

`systemctl restart NetworkManager` 

Connectivity should be the same, to check you can ping an address or use `nnmcli con up ens192`

## Cockpit
first step is to deal with that pesky firewall

`firewall-cmd --permanent --zone=public --add-port=9090/tcp`

`firewall-cmd --permanent --zone=public --add-service=cockpit` or `systemctl enable --now cockpit.socket` both will enable

navigate to a browser, I used chrome on **wks01**, and go to https://10.0.5.234:9090

log in with server credentials (root or **william**)

take some time to check out all the new stuff

under the system tab, go to join domain and fill in the text boxes with william.local domain information

Back on **test-william**, enter `visudo` and type in `%domain\ admins@william.local ALL=(ALL) ALL` to add in domain admins from the domain

### Dashboard
**adding the dashboard was the most challenging part of this lab for me, as i could not figure out how to even add the damn thing**

--> `yum install cockpit-dashboard` <--

then **don't forget** to **reload** the **web interface** and **test-william**

### Adding another system
on **web01**

`yum install cockpit`

`systemctl enable --now cockpit.socket`

`firewall-cmd --permanent --zone=public --add-service=cockpit`

`firewall-cmd --reload`

on **wks01** web interface

go to our new dashboard that we finally figured out how to add and hit that blue plus button where it says servers

type in `10.0.5.200` and credentials
***
### Items of Research
[nmcli](https://github.com/Awesomehood/Tech_Journal/wiki/nmcli)

[cockpit](https://github.com/Awesomehood/Tech_Journal/wiki/cockpit)

[CentOS 8](https://github.com/Awesomehood/Tech_Journal/wiki/CentOS-8)
