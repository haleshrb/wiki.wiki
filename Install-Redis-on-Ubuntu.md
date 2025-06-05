##  Step 1: Update Your System
~~~
sudo apt update
sudo apt upgrade -y
~~~
## Step 2: Install Redis Server
~~~
sudo apt install redis-server -y
~~~
## Step 3: Enable Redis to Start on Boot
~~~
sudo systemctl start redis
sudo systemctl enable redis
~~~
###  Step 4: Verify Redis Installation
~~~
sudo systemctl status redis
~~~