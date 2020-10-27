With OSPF you want to add its directly connected networks

in (config)# 

`router ospf 1`

in (config-router)#

add the connected networks

`network 10.10.1.0 0.0.0.255 area 0`

`network 10.10.1.20 0.0.0.255 area 0`

`network 10.10.1.32 0.0.0.255 area 0`

do this for each router

### MD5 ospf auth

this is done for each interface one each router not just each connected network

`ip ospf message-digest-key 1 md5 {password}`

`area 0 authentication message-digest`