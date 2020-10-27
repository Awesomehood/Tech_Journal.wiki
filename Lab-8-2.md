**Go one router at a time, rather than looking at all of them at once**

in config t mode enter router bgp 3033 (or whatever the AS is)

**in (config-router)#:**

then you add peers with `neighbor 192.168.2.1 remote-as 1010`

you add networks with `network 192.168.1.0 mask 255.255.255.252`

**Check your work**

for bgp use `sh ip bgp summary`

for routing use `sh ip route`