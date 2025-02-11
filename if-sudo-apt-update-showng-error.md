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