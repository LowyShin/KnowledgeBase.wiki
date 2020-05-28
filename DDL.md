## Table

* Create Table

```sql
create table <tablename> (
Field1 varchar(100)
, Field2 number(10)
)
tablespace USR_D01
;
```

```sql
create table <tablename> tablespace USR_D01 as
select * from <tablenameorg>
;
```

