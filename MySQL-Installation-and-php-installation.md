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
