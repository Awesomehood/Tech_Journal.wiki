**This lab was all about learning the uses of git and a little taste of automation with a script that adds a user and allows them to login via SSH without a password.**

### Git
The first step is to install git

`sudo apt-get install git` on Ubuntu (docker01) and `sudo yum install git` on centos which is later on web01

Then we pull or clone a repository locally

`git clone https://github.com/awesomehood/Tech_Journal`

From there we create our desired directory structure 
mine is `home/william/Tech_Journal/SYS265/docker01` 

I also added a README file with `echo "docker01 configuration" >> README.md`

I moved my configuration files that were completed in previous labs to my new directories (linux, docker01, centos7)

Once you are ready to upload your changes do this process:

* `git add .` to add files and prepare them for commitment
* `git status`  to check the status
* `git commit -m " "` to commit the changes, with -m and " " adding a message in the quotes to the commit
* `git push` to push the committed changes to the repository
* `git checkout` if you've deleted a file locally and want to recover it

I did this on both docker01 (ubuntu) and web01 (centos)
### Hardening SSH Script
Our next task was to make a hardened SSH file which we called `secure-ssh.sh`. I created a directory alongside centos7 called public-keys to store any public keys. I then generated a RSA keypair using the following command

`ssh-keygen -t rsa -C "sys265"`

I then copied the generated key which was a .pub file to public-keys directory with this command while in the public-keys directory

`cp ~/.ssh/id_rsa.pub`

then finally I pushed the new changes to Github with process described above. 

Next, I went to docker01-william and pulled the repository to get the most updated version. Once that was done, I could added [this code](https://github.com/Awesomehood/Tech_Journal/blob/master/SYS265/linux/centos7/secure-ssh.sh) to `secure-ss.sh`. To use it I ran it with `bash secure-ssh.sh [username]`. What this does is create a user then copy the public key onto authorized keys in docker01, then you can go to web01 and ssh to docker01 without a password
***
### Items of research
* [Git](https://github.com/Awesomehood/Tech_Journal/wiki/git)
* [SSH](https://github.com/Awesomehood/Tech_Journal/wiki/ssh)
* [Public Key](https://github.com/Awesomehood/Tech_Journal/wiki/public-key)