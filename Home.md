## Ubuntu server setup from scratch

### Create pulse user
```
adduser pulse
passwd 
su - pulse
sudo ls /root
```

### setup IST
```
sudo rm /etc/localtime
sudo ln -s /usr/share/zoneinfo/Asia/Kolkata /etc/localtime
```
### ADD git
```
sudo apt-get install git -y
git config --global user.name "$USER $(hostname)"
git config --global user.email "$USER@$(hostname)"
```
### Disable root login keeping root user login open may lead to security issues, hacks

```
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

```
### Generate SSH key if u like to clone any repo or to use ssh-copy-id

```
ssh-keygen -t rsa -b 4096 -C "$(git config --global user.email)"
```
### Add ssh public key to github([tech.shoppre@gmail.com](mailto:tech.shoppre@gmail.com)) https://github.com/settings/ssh/new
```
cat ~/.ssh/id_rsa.pub
```
### Ensure ssh-agent is enabled

```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
```
### install iptables
```
sudo apt-get install iptables-persistent
sudo systemctl start iptables
sudo systemctl enable iptables
```
### IPTables works on the basis of rules clean all rules by below commands

```
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -F
```
### keep established connections

```
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
ssh port for all
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```
### enable mysql port
```
sudo iptables -A INPUT -p tcp --dport 3306 -j ACCEPT
```
### loopback - means local network

```
sudo iptables -I INPUT 1 -i lo -j ACCEPT
sudo iptables -A INPUT -j DROP # should be always at the last - drop all other traffic
```
### Finally Save Rules

```
sudo iptables-save | sudo tee /etc/iptables/rules.v4 > /dev/null
sudo systemctl restart iptables
```
### Install nginx

```
sudo apt install nginx
```
### install pm2
### install certbot
### install PHP 7.2.34


# setup nginx file
### goto inside the nginx file and change the user - pulse
```
sudo nano /etc/nginx/nginx.conf 
```
### start pm2 
```
pm2 ls
pm2 desc 
pm2 start app.js --name="name of server"
```
### pm2 run - go-to file location and run the command
```
pm2 start app.js --name="name of server"
```
### location of pm2 server
```
cd /home/pulse/shoppre/courier/server/
```

# setup PHP
### update the user and group and listen.owner =  listen.group = 
```
sudo nano /etc/php/7.2/fpm/pool.d/www.conf
```
### update nginx fastcgi_pass like below - get fastcgi port from  listen direcotry in (/etc/php/7.2/fpm/pool.d/www.conf)
```
fastcgi_pass unix:/run/php/php7.2-fpm.sock;
```
### confile setup
```
cd /etc/nginx/conf.d/
```
### Change the config file - fastcgi_pass    unix:/run/php/php7.2-fpm.sock;
```
sudo nano staging-www.shoppre.com.conf 
```


