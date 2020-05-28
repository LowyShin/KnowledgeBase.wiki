## Update

* Update join
```sql
update TMEMBER M
set MPNT = (select M.MPNT + Q.MPNTCHRG from CHRGEQUEUE Q where M.UID = Q.UID)
where exists (select 1 from CHRGEQUEUE QC where QC.UID = M.UID)
```

## String

* SUBSTR(Substring, left, right)
```sql
/* if you want using left */
select SUBSTR('mystr', 1, 3)
-- result : mys

/* if you want using right */
select SUBSTR('mystr', -3)
-- result : str

/* if you want using substring */
select SUBSTR('mystr', 3, 2)
-- result : st

```

## Math

* mod
```sql
select mod(10, 7) from dual;
-- result : 3
```
