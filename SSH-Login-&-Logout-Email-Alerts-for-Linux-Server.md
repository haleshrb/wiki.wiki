# Script Location
## Create the alert script:
~~~
sudo nano /usr/local/bin/login_logout_alert.sh
~~~
# Paste:
~~~
#!/bin/bash
EMAILS="yourmail1@example.com,yourmail2@example.com"
HOSTNAME=$(hostname)
USER_NAME=$(whoami)
IP_ADDRESS=$(echo $SSH_CONNECTION | awk '{print $1}')
TIMESTAMP=$(date)

if [ "$PAM_TYPE" = "open_session" ]; then
    SUBJECT="LOGIN ALERT: $USER_NAME logged into $HOSTNAME"
    MESSAGE="User $USER_NAME logged into $HOSTNAME from IP $IP_ADDRESS at $TIMESTAMP"
elif [ "$PAM_TYPE" = "close_session" ]; then
    SUBJECT="LOGOUT ALERT: $USER_NAME logged out of $HOSTNAME"
    MESSAGE="User $USER_NAME logged out of $HOSTNAME from IP $IP_ADDRESS at $TIMESTAMP"
else
    exit 0
fi

echo "$MESSAGE" | mail -s "$SUBJECT" "$EMAILS"
~~~
# Save and exit.
# Make executable:
~~~
sudo chmod +x /usr/local/bin/login_logout_alert.sh
~~~
