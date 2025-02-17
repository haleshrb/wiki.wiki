##  install Node.js 16.13 on your Ubuntu server 
~~~
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt install -y nodejs
node -v

npm -v

~~~
