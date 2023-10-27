# Check List

**===========================================**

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

### Enable Fire Wall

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
          Add line `allow-guest=false` to lightdm.cong

***





