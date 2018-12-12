### PostreSQL server installation

Make sure that the latest, 11.X version is installed.

Docker installation
> docker run --name postgres -e POSTGRES_PASSWORD=secret -p 5432:5432 -d postgres 

### PostreSQL client installation

Standard PostgreSQL client

Check remote connection (server host name is thinkde)
> psql -h thinkde -U admin

### Prepare performance database and user

> CREATE DATABASE perfdb;
> CREATE USER perf WITH PASSWORD 'secret';

Make sure that the user **perf** can connect and create tables.

> psql -h thinkde -U perf perfdb
```sql
create table x (x int);
insert into x values(1);
select * from x;
drop table x;
```