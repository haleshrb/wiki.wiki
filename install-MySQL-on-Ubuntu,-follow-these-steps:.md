
# Step 1: Update Package Information
~~~
sudo apt update

~~~

## Step 2: Install MySQL Server
~~~
sudo apt install mysql-server

~~~
## Step 3: Secure MySQL Installation
~~~
sudo mysql_secure_installation

~~~

## Step 4: Start and Enable MySQL Service
~~~
sudo systemctl start mysql
sudo systemctl enable mysql

~~~
## Step 5: Verify MySQL Installation
~~~
sudo systemctl status mysql

~~~
# Create pulse user

~~~
adduser pulse
passwd pulse
su - pulse
sudo ls /root

~~~
# setup IST

~~~
sudo rm /etc/localtime
sudo ln -s /usr/share/zoneinfo/Asia/Kolkata /etc/localtime
~~~
# Disable root login keeping root user login open may lead to security issues, hacks

~~~
 sudo sed -i '/#PermitRootLogin yes/c\PermitRootLogin no' /etc/ssh/sshd_config
    sudo systemctl restart sshd
    Edit ssh config: 
       sudo nano /etc/ssh/sshd_config
    Change this line:
       PasswordAuthentication no
    to
       PasswordAuthentication yes
    Restart daemon: 
    sudo systemctl restart sshd

~~~


### Editing if sudo apt update shows an error


# Step 1: Remove the MySQL APT Config and Reconfigure It
~~~
sudo dpkg --purge mysql-apt-config

~~~

# Reconfigure MySQL APT config:

~~~
sudo dpkg-reconfigure mysql-apt-config

~~~

# After reconfiguring, update the apt package list:

~~~
sudo apt update

~~~



### Remove sudo in MySQL 
~~~
sudo mysql -u root -p
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'your_new_password';
FLUSH PRIVILEGES;

~~~