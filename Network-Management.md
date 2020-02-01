# Network Management with Zabbix
### SElinux
* Log into CentOS
* Open SElinux config file and edit the file
`/etc/sysconfig/selinux`
* Change “SELINUX=enforcing” to  “SELINUX=disabled”

`reboot`

### Apache
Enter the following commands

`yum -y install httpd`

`systemctl status httpd`

`systemctl start httpd`

`systemctl enable httpd`

### Repositories
Install epel and remi repositories

`yum -y install epel-release`

Disable the PHP 5 repositories and enable the PHP 7.2 one

`yum-config-manager --disable remi-php54`

`yum-config-manager --enable remi-php72`

### PHP
Install

`yum install php php-pear php-cgi php-common php-mbstring php-snmp php-gd php-pecl-mysql php-xml php-mysql php-gettext php-bcmath`

Enter your time zone

`vim /etc/php.ini`

`date.timezone = New_York`

###MariaDB
Install

`yum --enablerepo=remi install mariadb-server`

`systemctl start mariadb.service`