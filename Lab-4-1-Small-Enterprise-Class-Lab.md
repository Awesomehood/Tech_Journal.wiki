[Subnet Table](https://imgur.com/a/63AMrYI)

`enable`

`config t`

`interface vlan xxx | interface range FastEthernet 0/x-x`

`ip helper-address x.x.x.x`

`ip address {ip} {then netmask}`

`no shutdown (VLAN 1)`

`switchport access vlan x (interface range)`
