## [IPs](https://docs.google.com/spreadsheets/d/1gUnLRydN3Wa9wmmOlgyGaSkRHsC4F2TLMNTsMXNv9kY/edit#gid=0)

### On Log01

make /etc/syslog.conf look like this

`#$ModLoad imudp`

`#$UDPServerRun 514`

`#$ModLoad imtcp`

`#$InputTCPServerRun 514`

### to get the custom rsyslog config

`wget http://sec350webserver/sec350/03-sec350.conf`

**copy that to /etc/rsyslog.d**

### Splunk

**to install**

`wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm`

`rpm -ivh splunk-8.0.5.rpm`

`cd /opt/splunk/bin`

`./splunk start --accept-license`

`./splunk enable boot-start`

### splunk data set up

Go to Settings → Data Inputs → Files and Directories → New Local File and Directory

File or Directory = /var/log/remote-syslog

Select source of Operating System->linux_messages_syslog

Select segment 4 of the log path

Create new index called remote-syslog

Search for data by using index="remote-syslog"

