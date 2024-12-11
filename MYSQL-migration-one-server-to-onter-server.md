# my migration
### fir copy sql file in the server commamn
~~~
mysqldump -u root -p --all-databases > all_databases.sql
~~~
### dumpp export command in other server
~~~
mysql -u root -p < /path/to/destination/all_databases.sql
~~~
