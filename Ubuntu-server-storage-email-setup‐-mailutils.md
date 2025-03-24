# How to Change the Hostname on an Ubuntu Server
## Step 1: Check the Current Hostname
~~~
hostname
~~~
## Step 2: Change the Hostname
### To change the hostname, use the following command, replacing parcel.shoppre.com with your desired hostname:
### You must use a verified domain under shoppre.com for it to work. For example, inditrunk.shoppre.com will work because shoppre.com is a verified domain. However, inditrunk.com will not work since it is not under shoppre.com.
~~~
sudo hostname parcel.shoppre.com
~~~
## Restart hostname-related services:
~~~
sudo systemctl restart systemd-logind
~~~
# Install mailutils and Configure SMTP on Ubuntu
## 1. Install mailutils (if not installed)
###  (During installation, it may ask for a default mail configuration. Choose "Internet Site" when prompted.)
~~~
sudo apt update
sudo apt install mailutils 
~~~
# 2. Configure Postfix for SMTP Relay
~~~
sudo nano /etc/postfix/main.cf
~~~
###  For AWS SES SMTP (Amazon SES)(change settings based on your SMTP provider)
~~~
relayhost = [email-smtp.us-east-1.amazonaws.com]:587
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
smtp_use_tls = yes
smtp_tls_security_level = encrypt
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
~~~
#  3. Add SMTP Authentication Details
## Create or edit the file /etc/postfix/sasl_passwd:

~~~
sudo nano /etc/postfix/sasl_passwd
~~~
# Add your AWS SMTP credentials:
###  Replace AKIXXXXXXXXXXXX and BF1XXXXXXXXXXXX with your actual AWS SES SMTP username and password.


~~~
[email-smtp.us-east-1.amazonaws.com]:587 AKIXXXXXXXXXXXX:BF1XXXXXXXXXXXX
~~~
## Secure the file:
~~~
sudo chmod 600 /etc/postfix/sasl_passwd
~~~
## Hash the password file:
~~~
sudo postmap /etc/postfix/sasl_passwd
~~~

# Restart Postfix
~~~
sudo systemctl restart postfix
sudo systemctl status postfix
~~~
# 📧 Send a Test Email
~~~
echo "Test email from mailutils" | mail -s "SMTP Mail Test" halesh@shoppre.com
~~~


# script checks the disk usage of the root (/) partition and sends an email alert if it exceeds the defined threshold (80%).
~~~
#!/bin/bash

# Get disk usage percentage (only the number)
CURRENT=$(df --output=pcent / | tail -1 | tr -dc '0-9')
THRESHOLD=80

# Email details
SUBJECT="Disk space alert phpapp1 server(44.204.108.206)"
EMAILS="punith@shoppre.com halesh@shoppre.com"

# Check if current usage is above threshold
if [ "$CURRENT" -gt "$THRESHOLD" ]; then
    echo -e "Your root partition remaining free space is critically low. Used: $CURRENT%" | mailx -s "$SUBJECT" $EMAILS
fi
~~~
# Steps to Use:
## 1. Save this script as checkDisk.sh
## 2. Make it executable:
~~~
chmod +x checkDisk.sh
~~~

