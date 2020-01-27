# 1/26/20
### SNMP on pfSense
* Go to wks01, firewall gui on browser
* find SNMP under services in drop down menu

` Enable the SNMP Daemon and its controls `

`Location: Lakeside`

`Contact: William Atwood`

`Community String: SYS265`

`Bind Interfaces: LAN`

* restart SNMP ♻️ 
### nmon01
* IP: `10.0.5.11`
* Standard Gateway and DNS settings for my network
* Hostname: `nmon01-william`
* add nmon01 to DNS
* Create sudo user, disable root SSH
* SSH via PuTTY from now on unless needed otherwise

* `sudo yum install net-snmp-utils`
* 