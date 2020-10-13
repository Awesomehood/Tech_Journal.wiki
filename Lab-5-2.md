### PAT

Follow [5-1](https://github.com/Awesomehood/Tech_Journal/wiki/Lab-5-1) setup, 

**Create the address pool**

ip nat pool [name] [public ip] [public ip end range] netmask [255.0.0.0]

**set up your access list**

access-list [#] permit [internal ip network] 0.0.0.255

R1(config)#ip nat inside source list [#] pool [name] overload
 