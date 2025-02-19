# Step 1: Install Nginx
~~~
sudo apt update
sudo apt install -y nginx

~~~
# After installation, start and enable Nginx:
~~~
sudo systemctl start nginx
sudo systemctl enable nginx
~~~
# Change Nginx User from www-data to pulse
~~~
cd /etc/nginx
sudo nano nginx.conf
~~~
# Find the following line:
~~~
user www-data;
~~~
# and change it to:
~~~
user pulse;
~~~
# Restart Nginx
~~~
sudo systemctl restart nginx
~~~


## Install PHP 8.3
#  To install PHP 8.3, run the following commands

~~~
sudo apt update
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
sudo apt install -y php8.3 php8.3-fpm php8.3-cli php8.3-mysql php8.3-common php8.3-xml php8.3-mbstring php8.3-zip php8.3-curl
~~~
# Once installed, start and enable PHP-FPM:
~~~
sudo systemctl start php8.3-fpm
sudo systemctl enable php8.3-fpm
~~~


## Configure PHP-FPM
# Change User and Group in www.conf
~~~
cd /etc/php/8.3/fpm/pool.d
sudo nano www.conf
~~~
# Find and modify the following lines:
~~~
user = www-data
group = www-data
listen.owner = www-data
listen.group = www-data
~~~
# Change them to:
 ~~~
 user = pulse
 group = pulse
 listen.owner = pulse
 listen.group = pulse
~~~
# Restart PHP-FPM
~~~
sudo systemctl restart php8.3-fpm
~~~

