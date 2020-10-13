### Static NAT 


to configure the router set interfaces with the commands:

* enable
* configure
* interface [interface desired]
* ip address [interface ip] [255.0.0.0]
* no shutdown
* exit
* interface [serial desired]
* ip address [interface ip] [255.0.0.0]
* no shutdown

To configure a route:

`R1(config)#ip route [source] 255.0.0.0 [destination]`

`R0(config)#ip route [NAT Address] 255.0.0.0 [destination]`

### setting up NAT
R1(config)#interface [inward facing interface]
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface [outwards facing interface]
R1(config-if)#ip nat outside
R1(config-if)#exit

_On the border router_
* ip nat inside source static [private ip] [mapped ip]
