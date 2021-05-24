## [IPs](https://docs.google.com/spreadsheets/d/1gUnLRydN3Wa9wmmOlgyGaSkRHsC4F2TLMNTsMXNv9kY/edit?usp=sharing)

### commands to remember for vyos 

Always remember to set a description for your firewall or interface settings 

`conf` to get to configure mode

`set interfaces ethernet eth0 description SEC350-WAN`

`set system host-name <hostname>`

`show interfaces`

`set interfaces ethernet <interface_name> address <ip/cidr>`

`set protocols static route 0.0.0.0/0 next-hop <next-hop>`

`set system name-server <ip of name server>`

`delete interfaces ethernet <interface name> address dhcp`

### how to configure vyos firewall for NAT 

`set nat source rule 10 description <NAT FROM DMZ to WAN>`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address <netid/cidr>`

`set nat source rule 10 translation address masquerade`

`show nat source rule 10`

## WEB01

nmtui for networking
 
### Important log commands for Web01

`tail -f /var/log/messages`

`logger -t test TESTFROMWEB01TOLOG01`

### Web01 user commands

`adduser username`

`passwd username`

`usermod -aG wheel username`

### centOS firewall

`firewall-cmd --add-port 80/tcp --permanent`

`firewall-cmd --add-port 443/tcp --permanent`

`firewall-cmd --reload`

#