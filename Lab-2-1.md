`>` = usermode

`#` = admin mode

`(config)#` = config mode

To get from user mode to admin mode, type "enable"

To get from admin mode to config mode, type "config" 

type `exit` to go back (like cd ..)

**If you wanna create vlans from the console**

`(config)#interface vlan <desired_number>`

`(config-if)#description <desired_description>`

**If you wanna set multiple ports at once**

`(config)#interface range FastEthernet 0/x-y`

`(config-if-range)#switchport access vlan x`

**if you wanna turn on routing on a multi layer switch**

`(config)#ip routing (enables routing)`

`(config)#interface vlan <desired_vlan_number> (specify vlan to config)`

`(config-if)#ip address <ip_address> <subnet_mask> (set the ip address for vlan on a routing switch)`
