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

### MariaDB
Install

`yum --enablerepo=remi install mariadb-server`

`systemctl start mariadb.service`

`systemctl enable mariadb`

`mysql_secure_installation`

Say Y to questions brought up

### Zabbix
Login to the new MariaDB server you set up

`mysql -u root -p`


you can choose any name for your database name

`Create database zabbixdatabase;`

create a user and give privileges

`create user 'username'@'localhost' identified BY 'password';`


`grant all privileges on fosslinuxzabbix.* to zabbixuser@localhost ;`

`flush privileges;`

Add the zabbix repository

`rpm -ivh https://repo.zabbix.com/zabbix/4.0/rhel/7/x86_64/zabbix-agent-4.0.17-1.el7.x86_64.rpm`

Install Zabbix

`yum install zabbix-server-mysql  zabbix-web-mysql zabbix-agent zabbix-get`

### Zabbix configuration
Config file

`vim /etc/httpd/conf.d/zabbix.conf`

find the following and change it to your time zone

`php_value date.timezone`

Make it so all the parameters match the following

`php_value max_execution_time 300`

`php_value memory_limit 128M`

`php_value post_max_size 16M`

`php_value upload_max_filesize 2M`

`php_value max_input_time 300`

`php_value max_input_vars 10000`

`php_value always_populate_raw_post_data -1`

`php_value date.timezone Australia/Sydney`

Don't forget to restart HTTPD

`systemctl restart httpd`

Change directory to the zabbix directory, keep in mind the version of zabbix you installed, if it different than the one stated change the number

`cd /usr/share/doc/zabbix-server-mysql-4.0.17/`

Import the MySQL dump file

`zcat create.sql.gz | mysql -u username -p databasename`

Now we can modify the zabbix server config file

`vim /etc/zabbix/zabbix_server.conf`

Edit so it matches the following

`DBHost=localhost`

`DBName=databasename`

`DBUser=username`

`DBPassword=password`

Restart Zabbix

`systemctl status zabbix-server`

Enable turn on at system boot

`systemctl enable zabbix-server.service`

modify firewall rules

`firewall-cmd --add-service={http,https} --permanent`

`firewall-cmd --add-port={10051/tcp,10050/tcp} --permanent`

`firewall-cmd --reload`

`systemctl restart httpd`

### Zabbix Setup
Go to web browser and go to http://10.0.5.11/zabbix

Click next

Make sure it says OK on all the pre-requisites

Add database details, 0 is default port

10050 is the port that you want, name is not mandatory

after installation you should get a log in screen

Default login is Username = admin, password = zabbix

### Zabbix Agents - Windows

c:/zabbix/zabbix_agentd.exe --config c:/zabbix/zabbix_agentd.win.conf --install
1. Make a folder in the C: drive called "zabbix"
2. download desired zabbix agent at https://www.zabbix.com/download_agents 
3. extract file to c:/zabbix/
4. copy the contents from the config file into the bin file
5. in a txt editor open zabbix_agentd_win.conf
6. modify server line and hostname line
 server=10.0.5.11
Hostname=mgmt01-michael
(Both are caps sensitive)
7. Go to the directory in which zabbix was downloaded via cmd.
8. run the command 
zabbix_agentd.exe -c c:\zabbix\zabbix_agentd.conf --install
followed by
zabbix_agentd.exe --start
9. Then you need to enable the service through the firewall by going to firewall and adding it as a verified service.

### Zabbix Agents - CentOS

`yum update`

`yum upgrade`

Install Zabbix repo

`rpm -ivh https://repo.zabbix.com/zabbix/4.0/rhel/7/x86_64/zabbix-agent-4.0.17-1.el7.x86_64.rpm`

`yum install zabbix-agent`

edit config file 

`vim /etc/zabbix/zabbix_agentd.conf`

Make sure this matches 

Server= 10.0.5.11 (or wherever your zabbix server is)
ServerActive= 10.0.5.11 (same as the server)
Hostname=nmon01-yourname

update firewall

`firewall-cmd --add-port=10050/tcp --permanent`

`firewall-cmd --reload`

check if running

`systemctl status zabbix-agent`

Log into the zabbix server

Configuration > Hosts > Create host to add your host

Set your hostname, and group, say linux servers if you want

add the ip address and the name of the host in your dns (web01-yourname)

next, navigate to Templates > Link new templates, and choose Template OS Linux, then hit add and then add again

### Triggers
1. Go to Configuration, hosts, select your hosts, then click on desired host -> triggers
2. Set triggers, each system has the zabbix agent is down already built in, and for linux the HDD space is built in as well and it is 
{web01:vfs.fs.size[/boot,pfree].last(0)}<80
3.For windows it also was built in so we just copied and made a new trigger via the same process which was 
{mgmt01-michael:vfs.fs.size[C:,pfree].last(0)}<X(space capacity)

For the HDD, to test it

fallocate -l 1gb -n test.txt (makes a 1gb size file known as test.txt)
