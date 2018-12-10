### Oracle server installationdocker-images/OracleDatabase/SingleInstance/dockerfiles

It is possible to utilize Docker version of Oracle.

Download Oracle zip image. For Oracle 18.3 **LINUX.X64_180000_db_home.zip** file.

https://www.oracle.com/technetwork/database/enterprise-edition/downloads/oracle18c-linux-180000-5022980.html

Read the description
https://github.com/oracle/docker-images/tree/master/OracleDatabase/SingleInstance

Next step is to clone the repository.

>  wget https://github.com/oracle/docker-images/blob/master/OracleDatabase/SingleInstance/dockerfiles/buildDockerImage.sh

> cd docker-images/OracleDatabase/SingleInstance/dockerfiles

Next step is to copy LINUX.X64_180000_db_home.zip to 18.3.0 directory.

Run the build command:

> ./buildDockerImage.sh -e

Start the container and wait until the database is ready.

> docker run --name oracle -e ORACLE_PWD=oracle  -p 1521:1521 -p 5500:5500 oracle/database:18.3.0-ee


