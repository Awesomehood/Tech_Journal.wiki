### First steps 

Change the hostname and the passwords (config mode)
```
set system host-name vyos-william
set system login user vyos authentication plaintext-password PASSWORD
commit
save
```
### Interface set up

```
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address
set interfaces ethernet eth0 description
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
exit
```
### NAT rules
```
configure
set nat source rule 10 description “NAT FROM LAN to WAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address LAN-IP-Address/24
set nat source rule 10 translation address masquerade
set nat destination rule 10 description "NAT FROM WAN HTTP to LAN"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address address-to-translate
set nat destination rule 10 translation port 80
set nat destination rule 11 description "NAT FROM WAN SSH to LAN"
set nat destination rule 11 destination port 22
set nat destination rule 11 inbound-interface eth0
set nat destination rule 11 protocol tcp
set nat destination rule 11 translation address address-to-translate
set nat destination rule 11 translation port 22
commit
save
```
###DNS and SSH forwarding
configure
set service ssh port 22
set service ssh listen-address LAN-IP-Address
set service dns fowarding system
set service dns forwarding listen-address gateway-firewall-IP
set service dns forwarding allow-from LAN-IP-Address/24
commit
save