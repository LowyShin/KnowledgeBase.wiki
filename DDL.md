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

* Copy table
```sql
create table <tablename> tablespace USR_D01 as
select * from <tablenameorg>
;
```

* Change table name
```sql
ALTER TABLE TAB_A RENAME TO TAB_B;
```

## Add Constraint(PK, Primary Key)

Find primary key from original table
```sql
select OWNER, CONSTRAINT_NAME, TABLE_NAME from all_constraints where CONSTRAINT_TYPE = 'P' and TABLE_NAME = '<tablename>';
```

Add primary key
```sql
alter table <tablename>
add constraint <tablename>_PK primary key (<Field1>) ;
```

## Get ddl script

```sql
-- if use long when ddl script be truncated
set long 100000
select dbms_metadata.get_ddl('TABLE','TableName','Owner') from dual;
select dbms_metadata.get_ddl('Procedure','ProcedureName','Owner') from dual;
```
