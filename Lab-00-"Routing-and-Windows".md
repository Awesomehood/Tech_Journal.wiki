## 1/19/20 - Lab 00 "Routing and Windows"
### Initial steps
* Make sure Network adapter 1 is set to LAN-william.atwood with the exception of fw01 which should have Network adapter 2 set to LAN-william.atwood

### Firewall
* We have set up the firewall a couple times now so this part should be quite easy, the important bits are as follows

`not using VLANs`

` VMX0/em0 and VMX1/em1 are WAN and LAN respectively`

` WAN interface will be set to your assigned IP, while the LAN IP will be set to 10.0.5.2/24`

` WAN upstream gateway address is 10.0.17.2`

` not using IPv6 on WAN nor LAN`

` not using the firewall for DHCP on the LAN`

` Do not revert to http`
* firewall config will be completed upon setup of wks01

### Wks01
 * Normal Windows setup, ip = 10.0.5.100 255.255.255.0, gateway and dns of 10.0.5.2, hostname set to wks01-william
(**CHANGE DNS SETTING TO 10.0.5.5 ONCE AD IS SET UP**)
* Go to 10.0.5.2 on your browser and follow the setup wizard and change only these things

` hostname:fw01-william`

` domain:william.local`

` Primary DNS Server 8.8.8.8`

` Uncheck block RFC1918 Private Networks`

### AD02 - Server Core
Change admin password and once you are in set these settings using sconfig

` IP: 10.0.5.5`

` Netmask: 255.255.255.0`

` Gateway: 10.0.5.2`

`Computer name: ad02-william`

`manual windows update`

` Preferred DNS 10.0.5.2 (make sure you change to 10.0.5.5 once you get all set up) `

* after reboot, type the following commands in the command line`

`powershell`

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

`Install-ADDSForest -DomainName william.local`

* after all the install prompts, it should now say william\administrator in whoami`
### MGMT01 
* Configure like normal windows, Ip 10.0.5.10, dns = 10.0.5.5, hostname = mgmt01-william, and join it to * * domain then reboot
* log in as a domain user not local user
* install the following features

`Remote Server Administration Tools`
       
` Role Admin Tools`
              
`ad ds and ad lds tools, dhcp and dns server tools and file service tools`

* Add ad02 to list of managed servers
* add the doman user and domain admin with my name
* create reverse lookup zone for 10.0.5
* create A  and PTRrecords for fw01, ad02, mgmt01
### Terms of research
* [Powershell](https://github.com/Awesomehood/Tech_Journal/wiki/Powershell)
* [Virtualization](https://github.com/Awesomehood/Tech_Journal/wiki/Virtualization)
* [pfSense ](https://github.com/Awesomehood/Tech_Journal/wiki/pfSense)

***