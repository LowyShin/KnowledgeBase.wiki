
* Pick yesterday, then set first date of that month and set last date of that month.
```sql
select 
  TO_DATE(TO_CHAR(ADD_MONTHS(SYSDATE, -1), 'YYYYMM') || '01000000', 'YYYYMMDDHH24MISS') as MoFirstDt
  , TO_DATE(TO_CHAR(SYSDATE, 'YYYYMM') || '01000000', 'YYYYMMDDHH24MISS') - 1 as MoLastDt
from dual;
```
