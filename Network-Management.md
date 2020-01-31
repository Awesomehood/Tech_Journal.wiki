# Network Management with Zabbix
### SElinux
* Log into CentOS
* Open SElinux config file and edit the file
`/etc/sysconfig/selinux`
* Change “SELINUX=enforcing” to  “SELINUX=disabled”

`reboot`

### Apache
* Enter the following commands

`yum -y install httpd`
