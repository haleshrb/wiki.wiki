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