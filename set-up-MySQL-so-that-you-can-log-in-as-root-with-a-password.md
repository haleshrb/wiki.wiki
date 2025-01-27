#  Enable Password Authentication for the root User

## 1. Log in to MySQL as root using sudo:
~~~
sudo mysql -u root
~~~
## 2. Switch to the mysql database:
~~~
USE mysql;
~~~
## 3. Check the current authentication plugin for the root user:
~~~
SELECT user, host, plugin FROM mysql.user WHERE user = 'root';
~~~
## 4.Update the authentication plugin to mysql_native_password and set a password:
~~~
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'your_secure_password';
FLUSH PRIVILEGES;
~~~
## 5. Exit MySQL:
~~~
EXIT;
~~~





# # 2. Verify the Setup
## 1. Test logging in with the password:
~~~
mysql -u root -p
~~~
## 2. Enter the password you just set, and you should be logged in.


