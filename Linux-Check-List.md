# Check List


## Easy----->Difficult

## Terms & Common Commands:

   `sudo` Run Command As Administrator

   `nano` Open An Edit A Text File

   `apt-get` Used to Download, Install, & Update Application In Linux
 
***
## GUI:
(Place Holder text)
***
## Command Prompt:

### BECOME ROOT

       `sudo -i` or `su -`

### Update EVERYTHING!!

       `sudo apt-get update && apt-get upgrade && apt-get dist-upgrade`

### Install & Enable Fire Wall

       `sudo apt-get install ufw && ufw enable`

### Adding User

       `sudo useradd [USERNAME]`

### Changing Or Adding Password

       `sudo passed [USERNAME]`

### Remove User

       `sudo userdel [USERNAME]`

### Give User Sudo Privileges

       `sudo usermod -aG sudo [USERNAME]`

### Remove Sudo Privileges From User

       `sudo deluser [USERNAME] sudo`

### Change Password Setting

       `sudo nano /etc/login.defs`      

            change the values of PASS_MIN_DAYS (X Amount) to 7

            change the values of PASS_MAX_DAYS (X Amount) to 90

            change the values of PASS_WARN_AGE (X Amount) to 14   

### Add a minimum password length, password history, and add complexity requirement

       `sudo nano /etc/login.defs`

            Add `minlen=8` to the end of the line that has `pam_unix.so` in it

            Add `remember=5` to the end of the line that has `pam_unix.sp` in it

            Locate the line that has `pam_cracklib.so` in it. If you cannot find that line, install cracklib with `sudo apt-get install libpam-cracklib`
            Add `ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-` to the end of that line

### Lock Root User
       `sudo passwd -l root`

### Disable Guest User
       `sudo nano /ect/lightdm/lightdm.conf`,
          Add line `allow-guest=false` to lightdm.conf

### Modifying Users

       `sudo usermod [USERNAME]`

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

### Find Hidden Files

       `ls -a`

### Check All Services 

       `service --status-all`


***

# Sources 
[Bobpaw Checklist](https://gist.github.com/bobpaw/a0b6828a5cfa31cfe9007b711a36082f#file-checklist-md)


