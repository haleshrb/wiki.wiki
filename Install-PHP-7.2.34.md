
##  Switch to a User with Sudo Privileges
### Log in as a user with sudo privileges.

```
su - username (pulse)

```
### Run the following command to open the sudoers file
```
sudo visudo
```
### This gives the user pulse sudo access without needing a password. If you want them to be prompted for a password, use:
```
pulse ALL=(ALL) ALL
```
# 
~~~
sudo systemctl restart php7.2-fpm
sudo systemctl restart nginx

~~~


### install PHP 7.2.34

```
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt install php7.2 php7.2-cli php7.2-fpm php7.2-mysql php7.2-xml php7.2-mbstring
```
