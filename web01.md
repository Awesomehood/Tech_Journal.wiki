### Set Up
Go to Nmtui and enter in the correct details

Change the hostname there too
### Users
```
adduser yourname
passwd yourname
usermod -aG wheel yourname
```
### HTTP Setup
```
sudo yum install httpd
systemctl enable httpd
firewall-cmd --permanent --add-port=80/tcp
firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --reload
```

### 2FA & SSH
SSH web01

- `vi /etc/ssh/sshd_config`
 - Change #PermitRootLogin yes to PermitRootLogin no
- `systemctl restart sshd`
- Download the google authenticator app on your mobile device
- `sudo yum update && sudo yum upgrade` to make sure you are up to date
- Download and install packages
```
sudo yum install wget
sudo wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo rpm -Uvh epel-release-latest-7.noarch.rpm
```
- `sudo yum install google-authenticator`
- `google-authenticator` 
-  A QR code and other important information will generate when you run the previous command, **take note!**
- Answer the following questions with yes
```
Do you want authentication tokens to be time-based (y/n) yes

Do you want me to update your "/home/<user>/.google_authenticator" file (y/n) yes

Do you want to disallow multiple uses of the same authentication token? This restricts you to one login about every 30s, but it increases your chances to notice or even prevent man-in-the-middle attacks (y/n) yes

By default, tokens are good for 30 seconds. In order to compensate for possible time-skew between the client and the server, we allow an extra token before and after the current time. If you experience problems with poor time synchronization, you can increase the window from its default size of +-1min (window size of 3) to about +-4min (window size of 17 acceptable tokens). Do you want to do so? (y/n) yes

If the computer that you are logging into isn't hardened against brute-force login attempts, you can enable rate-limiting for the authentication module. By default, this limits attackers to no more than 3 login attempts every 30s. Do you want to enable rate-limiting (y/n) yes
```

### SSH Config
- One last section for web01's config

1. `sudo vim /etc/pam.d/sshd`
2. at the bottom type this in and save and quit
    `auth required pam_google_authenticator.so nullok`
3. `sudo vim /etc/ssh/sshd_config`
4. Uncomment `ChallengeResponseAuthentication yes` Comment `ChallengeResponseAuthentication no`
5. Restart ssh `systemctl restart sshd`









[Google Authenticator in action](https://drive.google.com/file/d/1aTBV5jQUQahSEFHM2m7_uEHVR7w84WoU/view?usp=drivesdk)