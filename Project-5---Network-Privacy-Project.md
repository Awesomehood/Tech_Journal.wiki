* [Demo Video](https://drive.google.com/file/d/1XqxsJGna0JPiaf-s8X9o2F5qambYEdAR/view?usp=sharing)

## References 
[ZeroTier](https://www.zerotier.com/) is a free (with paid options) software that provides the abilities of a VPN and SD-WAN. 
* Used in setup - https://zerotier.atlassian.net/wiki/spaces/SD/pages/8454145/Getting+Started+with+ZeroTier 

## Overview

For this project, we decided to go with ZeroTier, and research what we could do with it. What we wanted to do was specially assign members to a network, like a developer and a client or two. This would be a remote network connection over different places and networks, but still, be secured by only allowing authorized users. 

## Objectives
* Add and Authorize members with ID tokens
* Monitor added members and their network details (Public IP, connection status)
* Maintain a secure Virtual LAN connection 
* Allow remote network traffic between connected devices on the network


***

# Build Procedures
There are two things that you need in order to set up your new network.

1. A Zerotier account
2. The Zerotier application on any devices you want to connect

### Zerotier Account
* Go to https://www.zerotier.com/
![step1](https://user-images.githubusercontent.com/54726457/140671406-7232a0c8-4f8f-4c4f-b887-19091b12a9c3.png)

* Go here to sign up with an account, where you can use whatever you want or sign in with Google, GitHub or Microsoft accounts.
* Once you have a new account, you should be redirected to https://my.zerotier.com/ and if not go there now
* The only tab you need to care about is the networks tab
![image](https://user-images.githubusercontent.com/54726457/140671960-ffd89621-e36d-4624-bb11-212bfcb04c68.png)

* Click on create a network, to create your network
* It will immediately create it, then click on the network to start configuration
![image](https://user-images.githubusercontent.com/54726457/140672133-357d8e2d-ea84-48ce-89f3-530c9e1e2f59.png)

* Make sure to name your network something that is not what they give you, or you can leave it like that, it just might not be as helpful. 
* Choose your access control type. The default setting is private and is recommended
![image](https://user-images.githubusercontent.com/54726457/140672339-35b3fa4e-28df-4ee9-9887-76d05f09d926.png)

* You do not need to change anything here if you do not want to, but you can change what ranges are automatically assigned to devices on your network, or make it manually assigned instead. Also, IPV6 addressing is an option here, as well as custom ranges for IPs. You can assign DNS information as well. 

* Adding members to the network is the next step, if you have already installed the ZeroTier application you can add the ID of the user before the user joins the network, this is not the default way of doing so but is fine to do

![image](https://user-images.githubusercontent.com/54726457/140672640-d5de818d-b414-4ad0-99d0-8aa7a5d66ee0.png)

* The other way of having members join, which does involve the authorization part of ZeroTier is joining from the Client using the Network ID

![image](https://user-images.githubusercontent.com/54726457/140673067-3b819c2c-0478-488a-b15b-4b6859a0c1d3.png)

Here is the members screen where you can manage members and authorize new connections, they will show up here if they try to connect to your network ID
![image](https://user-images.githubusercontent.com/54726457/140673984-5f014bbd-24cd-455b-8d41-b27714ab68e8.png)


### Windows Client Install
* On https://www.zerotier.com/download/ Choose the windows option 
* This should download a windows installer file (.msi) which will run you through the install
* If it is not already running, you can start the program from the start menu. 
* **It will not open a window!** go to the task bar where your command center is and click on the logo 

![image](https://user-images.githubusercontent.com/54726457/140674561-3fa0dbf8-a8e0-43b7-a100-e252f1a74511.png)

* Open the control panel
![image](https://user-images.githubusercontent.com/54726457/140674767-dadb25d6-f396-427f-a605-6c9b24345cd4.png)

* Enter the network ID of your network and you should added to the members list where you will need to be authenticated

### Ubuntu Client Install
* On the system you wish to add, download and install zerotier with `sudo curl -s https://install.zerotier.com | sudo bash`
![image](https://raw.githubusercontent.com/Awesomehood/Tech_Journal/master/NetworkPrivacyImages/b.PNG)
* When it is finished installing, you should receive a confirmation and a ZeroTier address - note this for later.
![image](https://raw.githubusercontent.com/Awesomehood/Tech_Journal/master/NetworkPrivacyImages/a.PNG)
* To establish a connection with the main server, you will need to obtain the network ID from the VPN admin or web client (if you have access to it). Enter it with the command `zerotier-cli join ################`, with the # symbols replaced with the network ID.

![image](https://raw.githubusercontent.com/Awesomehood/Tech_Journal/master/NetworkPrivacyImages/d.PNG)
* Check to make sure that ZeroTier is properly configured with `ip a`, which should look similar to the image below. You will not have an IP address at this point because you have not been authorized to be added to the network.
![image](https://raw.githubusercontent.com/Awesomehood/Tech_Journal/master/NetworkPrivacyImages/e.PNG)
* On the web console, you should be able to view that the system is trying to join the network
![image](https://raw.githubusercontent.com/Awesomehood/Tech_Journal/master/NetworkPrivacyImages/b4authorization.png)
* To join the network, get verified with the ZeroTier address that you provided earlier and simply checking the box for the machine.
![image](https://raw.githubusercontent.com/Awesomehood/Tech_Journal/master/NetworkPrivacyImages/afterauthorization.png)
* You should now be assigned an IP address on the ZeroTier Network.
![image](https://raw.githubusercontent.com/Awesomehood/Tech_Journal/master/NetworkPrivacyImages/f.PNG)