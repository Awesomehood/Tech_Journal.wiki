William Atwood
Assessment Notes 
FIREWALL
Change network adapter 1 to wan and 2 to lan for fw01, then launch that bad boi
Default username is root and password is Ch@mpl@1n!19
Assigning interfaces 
Do not configure VLANs now
The WAN interface name should be changed to em0
The LAN interface name should be changed to em1
select interface ip address
Select 2 again to pick the WAN interface
Do not use DHCP to configure the WAN IPv4 address
Enter my address of 10.0.17.168, /24
For the WAN, my upstream gateway is 10.0.17.2
Use the gateway as my IPv4 name server as well
respond no when asked about DHCP.
When asked about HTTP for the GUI, respond no (we want to use secure https)
Hit 2 again so we can configure the other interfaces ip
Select 1 to pick the LAN interface
not using DHCP
LAN IP Address is 10.0.5.2
/24
No upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
No DHCP
Do not enable a LAN DHCP Server
Do not revert to HTTP
Launch wks01
Create my local account william.atwood and add it to admin group
Cycle the log in (log out and in)
Set computer hostname wks01-william
Go to ipv4 properties and set that up (10.0.5.100 for ip, /24. 10.0.5.2 default)\
Go to 10.0.5.2  on browser 
Use opnsense password
Change the following
System wizard → General information
Hostname: fw01-william
Domain: william.local
System wizard → configure WAN interface 
RFC1918 Networks: uncheck “block private networks from entering via WAN”
System wizard → set root password
set it whatever, just write it down lol
Test by pinging champlain.edu from fw01, ip config and ping -n 1 google.com on wks01 and go to champlain.edu on browser  


DOMAIN CONTROLLER (DHCP and ADDS can be built in parallel)
Make sure network adpapter is on lan 
Launch ad01
Set the following
IP Address:  10.0.5.5
Netmask: 255.255.255.0
Gateway 10.0.5.2 (Make sure fw01 is running).
DNS 10.0.5.2
Discoverable option.  If this dialog shows up, select Yes for those systems on your LAN.
EST and set hostname to ad01-william
This is where the long reboot happens
Go do as much as the dhcp as you can while you wait
Manage → add roles and features → Select Active Directory Domain Services→ Add Features.  Pick Active Directory Domain Service
Check the box and hit add features
Choose the restart destination server option and select yes on the confirmation dialog
Another lengthy install

Click that link
In deployment config, select create a new forest, root domain name = william.local
Its ok for there to be an error
After another lengthy install and reboot
Go to DNS
Right click on my name and go to DNS manager
Navigate to the william.local folder
Right click
New host
Fw01-william
10.0.5.2
Create ptr
Go to reverse lookup zones
New zone

Create new ptr records from the a record of fw01 and ad01 by unchecking and apllying checking the update ptr box and re aply fw01’s properties (literally go to fw01-william properties
Go to AD DS
Go to AD users and computers

Create admin and non admin accounts
Set wk01’s ipv4 properties again

Change the hostname of wks01 and make sure its a member of the domain
Restart wks01
DHCP SERVER(DHCP and ADDS can be built in parallel)
Configure the network so it is my internal lan one
Launch 
Type nmtui once you are in, same as above for login info, to edit nmtui set ipv4 to manual
Restart server after all are inputted  systemctl restart network.
IP Address and Netmask 
10.0.5.3/24
Gateway
10.0.5.2
DNS
10.0.5.5
Search Domain
william.local
Hostname
dhcp01-william
Ifconfig
Add A and PTR record for dhcp-1 to DNS config on ad01,test by ping from wk01 to dhcp01
Ping google ad01 and fw01 (once ad and domain is set up)
Ssh to dhcp01 through powershell or putty
Go root or priviliged
mkdir sys255 , cd 255/ , sudo yum install tree
Sudo yum install dhcp
Nano + file path 

systemctl start dhcpd
systemctl enable dhcpd
firewall-cmd --list-all
Firewall-cmd --add-service=dhcp --permanent
Firewall-cmd --reload
Firewall-cmd --list-all
exit
Go to wks01 as privileged user
Change ipv4 properties to automatic and dns 
Ipconfig

DOMAIN AND NETWORK JOIN 
