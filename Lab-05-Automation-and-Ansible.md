### Setup
This lab was all about automation, specifically software installation and command execution. We used this on Ubuntu 18.04, CentOS 7 and Windows Server 2019. 
We used three new VMs in this lab 
* controller: 10.0.5.90 Ubuntu
* ansible1: 10.0.5.91 CentOS
* ansible2: 10.0.5.92 CentOS

And then we used mgmt01 for the windows VM

After getting them connectivitiy, we added PTR and A records for our three new VMs 

On **controller** we then changed the password of the user "deployer" to one we knew, if there was no such user we created them and make sure they were a sudo user
### Ansible Installation on controller
The follow are a series of commands to be issued into the command line on **controller** to install ansible

`sudo apt-add-repository ppa:ansible/ansible`

`sudo apt-get update`

`sudo apt-get install sshpass ansible -y`

`sudo apt-get install python-pip python-setuptools -y`

`sudo pip install wheel pywinrm pywinrm[kerberos]`

Ok, now with all that successful we will move to move to **ansible1 and 2** to get our sudo user set up
### Setting up deployer and passwordless SSH
We will be setting up deployer a bit different on **ansible1 and 2**, we will be editing a new file we create in `/etc/sudoers.d/` called `sys265`. Once created we will add this line, `deployer ALL=(ALL) NOPASSWD: ALL`which will allow the user deployer to elevate to root without a password

Next, we will create a RSA keypair on **controller** with `ssh-keygen -t rsa -C "sys265"`

Then, we will add public keys to **ansible 1 and 2** with `ssh-copy-id -i ./id_rsa.pub deployer@ansible1-william` and `ssh-copy-id -i ./id_rsa.pub deployer@ansible2-william` respectively.

Then I used a command to allow the passwordless SSH for 4 hours at a time, `ssh-add -t 14400`

To test your new access, use `ssh deployer@[hostname]` and login
### Using Ansible 
First we must set up a directory for ansible, `mkdir -p ansible/roles`, then cd to ansible and create a new file called inventory.txt, `vi inventory.txt`, add ansible1-william and ansible2-william on seperate lines and save the file. (esc --> :wq) 

To test the functionality of ansible 

`ansible all -m ping -i inventory.txt`

`ansible all -a pwd -i inventory.txt`

`ansible all -a hostname -i inventory.txt`

**To add a role to an ansible system:**
In inventory.txt, above the desired system add the role you want in brackets, for example for webmin it would be 

`[webmin]`

`ansible2-william`

Now to take advantage of this role we would use Ansible Galaxy to download scripts, to do that `ansible-galaxy install semuadmin.webmin -p roles/` where semuadmin is the author of the script and webmin is the role

**Playbooks**

While in the roles directory, create a file called [webmin.yml](https://github.com/Awesomehood/Tech_Journal/blob/master/SYS265/roles/webmin.yml) <-- my file

To execute your new playbook from the ansible directory `ansible-playbook -i inventory.txt roles/webmin.yml`

Now you can go to https://ansible2-william.william.local:10000

To make sure that ansible1 was not left lonely we also added a role there, I chose a role called DataDog, which can be found here https://galaxy.ansible.com/datadog/datadog. 

We followed the same steps that we did for webmin, which is 
* ansible-galaxy install datadog.datadog -p roles/
* create [datadog.yml](https://github.com/Awesomehood/Tech_Journal/blob/master/SYS265/roles/datadog.yml)
* run the playbook `ansible-playbook -i inventory.txt roles/datadog.yml`
* access the server IP address with web browser

### Automating Windows
The first step here is to test whether or not windows is even capable of using ansible! 

On **mgmt01-william** I installed a script with this command

`wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1`

Then I changed to admin powershell and ran the script 

`Unblock-File .\ansible.ps1`

`.\ansible.ps1 -Verbose`

Traveling back to the land of linux, we went to **controller** and added new lines to [inventory.txt](https://github.com/Awesomehood/Tech_Journal/blob/master/SYS265/inventory.txt), mainly a new group called [windows] and a tag to go with it [windows:vars]

Our next task after successful windows ansible testing was to use win_chocolatey to do remote deployment of software on mgmt01, we did this by adding yet another file in the roles folder, this time called windows_software.yml and adding our instructions, which included firefox and 7zip installs. My example is down below with the next paragraph. 

Next, we deployed the playbook `ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass`, which successfully installed 7zip and firefox. You can just as easily remove them by changing the state variable to absent rather than present. The final task was a installation of notepad++ through the same way as firefox and 7zip. [This is what my file looks like](https://github.com/Awesomehood/Tech_Journal/blob/master/SYS265/roles/windows_software.yml)

Finish the lab by running `C:\Programdata\chocolatey\bin\choco.exe list --local-only` to see the list of installed programs through ansible
