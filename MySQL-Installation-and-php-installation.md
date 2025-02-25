##  Step 1: Update Package Repository
~~~
sudo apt update && sudo apt upgrade -y
~~~
## Step 2: Install MySQL Server
~~~
sudo apt install mysql-server -y
~~~
## Step 3: Secure MySQL Installation
~~~
sudo mysql_secure_installation
### Check if MySQL is running:

~~~
## Step 4: Verify MySQL Service
~~~
sudo systemctl status mysql
~~~
### If it’s not running, start it:
~~~
sudo systemctl start mysql
~~~
### Enable MySQL to start on boot:
~~~
sudo systemctl enable mysql
~~~
## Step 5: Access MySQL
### Log in as root:
~~~
sudo mysql -u root -p
~~~
## Check Current Authentication Plugin
~~~
SELECT user, host, authentication_string, plugin FROM mysql.user;
~~~
## Change to Native Password
~~~
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'YourSecurePassword';
~~~
### (Replace 'YourSecurePassword' with a strong password of your choice.)and replace root in your user name 

## Step 4: Apply Changes
~~~
FLUSH PRIVILEGES;
~~~
## Step 5: Verify Authentication
~~~
SELECT user, host, authentication_string, plugin FROM mysql.user;
~~~
## Step 6: Restart MySQL
~~~
sudo systemctl restart mysql
~~~


# install phpMyAdmin 5.2.2
~~~
sudo apt update && sudo apt upgrade -y
sudo apt install software-properties-common apt-transport-https wget -y
cd /usr/share
sudo wget https://files.phpmyadmin.net/phpMyAdmin/5.2.2/phpMyAdmin-5.2.2-all-languages.tar.gz
sudo tar xvf phpMyAdmin-5.2.2-all-languages.tar.gz
sudo mv phpMyAdmin-5.2.2-all-languages phpMyAdmin
sudo rm phpMyAdmin-5.2.2-all-languages.tar.gz
~~~
# Set Proper Permissions
~~~
sudo chown -R pulse:pulse /usr/share/phpMyAdmin
sudo chmod -R 755 /usr/share/phpMyAdmin
~~~

****Resolving "Error Establishing a Database Connection" in WordPress
## Issue Overview(When setting up WordPress with MySQL and phpMyAdmin, you may encounter the following error:)
## Warning: mysqli_real_connect(): The server requested authentication method unknown to the client [caching_sha2_password] ...
Error establishing a database connection
## This issue occurs because MySQL is using caching_sha2_password authentication, which older PHP versions and WordPress do not support by default.

![image](https://github.com/user-attachments/assets/24cc70b1-a3d7-42b6-a204-535b1371e251)
****solution
## If the issue appears during setup, configure the MySQL user to use mysql_native_password.








