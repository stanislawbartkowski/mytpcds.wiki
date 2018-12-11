### MySQL server installation

Install MySQL or MariaDB. 

MariaDB - install the latest, 10.3 version. This version implements INTERSECT clause.

Docker MySQL
>docker run --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=secret -d mysql --default-authentication-plugin=mysql_native_password

