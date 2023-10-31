# Check List


## Easy----->Difficult

## Terms & Common Commands:
Place Holder Tex
***
## GUI:
(Place Holder text)
***
## Command Prompt:

### Update EVERYTHING!!

       `sudo apt-get update && apt-get upgrade && apt-get dist-upgrade`

### Install & Enable Fire Wall

       `sudo apt-get install ufw && ufw enable`

### Change Password Setting

       `sudo nano /etc/login.defs`      

            change the values of PASS_MIN_DAYS (X Amount) to 7

            change the values of PASS_MAX_DAYS (X Amount) to 90

            change the values of PASS_WARN_AGE (X Amount) to 14   

### Lock Root User
       `sudo passwd -l root`

### Disable Guest User
       `sudo nano /ect/lightdm/lightdm.conf`,
          Add line `allow-guest=false` to lightdm.conf

### Disable Root access with ssh

       `sudo nano /etc/ssh/sshd_config`

Set all listed lines to "**no**"

    PermitRootLogin no

    ChallengeResponseAuthentication no

    PasswordAuthentication no   

    UsePAM no 

    PermitEmptyPasswords no

### Remove anything Samba Related

       `apt-get remove .*samba.* .*smb.*`

### Remove Any Hacking Tools

       `find /home/ -type f \( -name "*.tar.gz" -o -name "*.tgz" -o -name "*.zip" -o -name "*.deb" \)`

### Remove Media Files (Music & Videos)

       `find /home/ -type f \( -name "*.mp3" -o -name "*.mp4" \)`

### Check All Services 

       `service --status-all`


***

# Sources 
[Bobpaw Checklist](https://gist.github.com/bobpaw/a0b6828a5cfa31cfe9007b711a36082f#file-checklist-md)


