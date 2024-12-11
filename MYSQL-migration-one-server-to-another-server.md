# mysql  migration
### fir copy SQL file in the server command
~~~
mysqldump -u root -p --all-databases > all_databases.sql
~~~
### dumpp export command in another server
~~~
mysql -u root -p < /path/to/destination/all_databases.sql
~~~
