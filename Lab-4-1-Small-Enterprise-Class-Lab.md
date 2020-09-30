[Subnet Table](https://imgur.com/a/63AMrYI)

**Commands to remember**

`enable`

`config t`

`interface vlan xxx | interface range FastEthernet 0/x-x`

`ip helper-address x.x.x.x`

`ip address {ip} {then netmask}`

`no shutdown (VLAN 1)`

`switchport access vlan x (interface range)`

**Steps**

1. Add your Router switch (Top)

2. Add your North, South, and Data Center Core switches (Middle)

3. Add your North, South, and Data Center Wing switches (Bottom)

4. Connect Core servers to the router with Copper crossover

5. 