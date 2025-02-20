# Install mailutils and Configure SMTP on Ubuntu
## 1. Install mailutils (if not installed)
## (During installation, it may ask for a default mail configuration. Choose "Internet Site" when prompted.)
~~~
sudo apt update
sudo apt install mailutils 
~~~
# 2. Configure Postfix for SMTP Relay
~~~
sudo nano /etc/postfix/main.cf
~~~
## For AWS SES SMTP (Amazon SES)(change settings based on your SMTP provider)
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
sudo nano /etc/postfix/sasl_passwd
~~~
# Add your AWS SMTP credentials:
## Replace AKIXXXXXXXXXXXX and BF1XXXXXXXXXXXX with your actual AWS SES SMTP username and password.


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

