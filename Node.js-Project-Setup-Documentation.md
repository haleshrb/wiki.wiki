## Step 1: Install Node.js, npm, and PM2
~~~
curl -fsSL https://rpm.nodesource.com/setup_16.x | sudo bash -
sudo yum install -y nodejs
~~~
#  Verify installation
~~~
node -v
npm -v
~~~
# Install PM2 globally
~~~
sudo npm install -g pm2

~~~
# Verify installation
~~~
pm2 -v
~~~
# Step 2: Install and Configure Nginx
~~~
sudo yum install -y nginx
~~~
# Change Nginx User from www-data to pulse
~~~
cd /etc/nginx
sudo nano nginx.conf
~~~
 ## Find the following line:
~~~
user www-data;
~~~
## and change it to:
~~~
user pulse;
~~~
## Restart Nginx
~~~
sudo systemctl restart nginx
~~~
# Step 3: Configure MySQL (phpMyAdmin) Access for Specific IP Address
## Log in to MySQL
~~~

sudo mysql -u root -p
~~~
## Replace your_ip_address with the required IP.
~~~
CREATE USER 'your_user'@'your_ip_address' IDENTIFIED WITH mysql_native_password BY 'your_password';
GRANT ALL PRIVILEGES ON *.* TO 'your_user'@'your_ip_address' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;
~~~
# Run Your Node.js Application with PM2
~~~
cd /path/to/your/project
pm install  # Install project dependencies
pm2 start app.js --name my-node-app  # Replace app.js with your main file
~~~
# Reload PM2
~~~
pm2 reload all
~~~
## PM2 save
~~~
pm2 save
~~~
## To check the status:
~~~
pm2 ls
~~~
## To view logs:
~~~
pm2 logs my-node-app
~~~














