### WKS01

The IP is 172.16.150.50, and the Netmask is 255.255.255.0. The gateway and DNS are 172.16.150.2

FW01

`set nat source rule 15 description "NAT FROM LAN to WAN"`

`set nat source rule 15 outbound-interface eth0`

`set nat source rule 15 source address 172.16.150.0/24`

`set nat source rule 15 translation address masquerade`

`set service dns forwarding listen-address 172.16.150.2`

`set service dns forwarding allow-from 172.16.150.0/24`

`commit`

`save`

### FW-MGMT

`set interfaces ethernet eth0 address 172.16.150.3/24`

`set interfaces ethernet eth0 description WILL-LAN`

`set interfaces ethernet eth1 address 172.16.200.2/28`

`set interfaces ethernet eth1 description Will-MGMT`

`set protocols static route 0.0.0.0/0 next-hop 172.16.150.2`

`set system name-server 172.16.150.2`

`commit`

`save`

### FW-MGMT

`set nat source rule 10 description "NAT FROM MGMT TO LAN"`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 172.16.200.0/28`

`set nat source rule 10 translation address masquerade`

`set service dns forwarding allow-from 172.16.200.0/28`

`set service dns forwarding listen-address 172.16.200.2`

`set system host-name fw-mgmt-william`

`commit`

`save`


#Set a static route on FW01

`set protocols static route 172.16.200.0/28 next-hop 172.16.150.3`

`commit`

`save`

# Reconfigure logging on fw01

`configure`

`set system syslog host 172.16.200.10 facility authpriv level info`

`commit`

`save `
