This lab was all about learning the uses of git and a little taste of automation with a script that adds a user and allows them to login via SSH without a password.

### Git
The first step is to install git

`sudo apt-get install git` on Ubuntu (docker01) and `sudo yum install git` on centos which is later on web01

Then we pull or clone a repository locally

`git clone https://github.com/awesomehood/Tech_Journal`

From there we create our desired directory structure 
mine is `home/william/Tech_Journal/SYS265/docker01` 

I also added a README file with `echo "docker01 configuration" >> README.md`

