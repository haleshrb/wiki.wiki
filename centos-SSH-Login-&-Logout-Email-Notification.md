# Create Login/Logout Mail Script (nano)
~~~
sudo nano /usr/local/bin/ssh_login_logout_mail.sh

~~~
~~~
#!/bin/bash

EMAIL="halesh@shoppre.com"
HOSTNAME=$(hostname)
DATE=$(date)
USER="$PAM_USER"
RHOST="$PAM_RHOST"
SERVICE="$PAM_SERVICE"
TYPE="$PAM_TYPE"

if [ "$TYPE" = "open_session" ]; then
SUBJECT="🔐 SSH LOGIN: $USER on $HOSTNAME"
BODY="
SSH LOGIN ALERT

User      : $USER
Server    : $HOSTNAME
IP        : $RHOST
Service   : $SERVICE
Time      : $DATE
"
elif [ "$TYPE" = "close_session" ]; then
SUBJECT="🚪 SSH LOGOUT: $USER on $HOSTNAME"
BODY="
SSH LOGOUT ALERT

User      : $USER
Server    : $HOSTNAME
IP        : $RHOST
Service   : $SERVICE
Time      : $DATE
"
else
exit 0
fi

echo "$BODY" | mail -s "$SUBJECT" "$EMAIL"
~~~
# Make Script Executable
~~~
sudo chmod +x /usr/local/bin/ssh_login_logout_mail.sh
~~~
# Update /etc/mail.rc (Using nano)
~~~
sudo nano /etc/mail.rc
~~~
~~~
set smtp=smtps://email-smtp.us-east-1.amazonaws.com:465
set smtp-auth=login
set smtp-auth-user=PASTE_SES_SMTP_USERNAME_HERE
set smtp-auth-password=PASTE_SES_SMTP_PASSWORD_HERE
set ssl-verify=ignore
set from=halesh@shoppre.com
~~~
# Enable PAM Execution for SSH
~~~
sudo nano /etc/pam.d/sshd
~~~
# Add this line at the END
~~~
session optional pam_exec.so /usr/local/bin/ssh_login_logout_mail.sh
~~~
# Restart SSH Service
~~~
sudo systemctl restart ssh
~~~
# est mail ONLY (Before running script)
~~~
echo "SES test from staging server" | mail -s "SES Test" halesh@shoppre.com
~~~
