## Product detail

* Product by edition and additional products(jp)
  * https://docs.oracle.com/cd/E16338_01/license.112/b56284/editions.htm#CJACGHEB

## Start and stop

* Starting Oracle service
  * Switching Oracle Account
    * `root@localhost#>su - oracle`
  * execute sqlplus
    * `oracle@localhost$>sqlplus / as sysdba`
  * start oracle instance
    * `SQL>startup`
  * exit from sqlplus
    * `SQL>quit`
  * startup listener
    * `oracle@localhost$>lsnrctl start`
  * referral docs 
    * kr : https://mkil.tistory.com/336

## Backup and Restore

* Cumulate differential backup and restore(jp)
  * https://www.atmarkit.co.jp/ait/articles/0611/02/news126_2.html
  * https://www.oracle.com/technetwork/jp/database/articles/kusakabe/kusakabe-8-5172663-ja.html
* Oracle stream(replication) official documentation
  * https://docs.oracle.com/cd/E16338_01/server.112/b61351/toc.htm
* Oracle stream (jp)
  * https://blogs.oracle.com/supportjp/oracle-database-oracle-streams

## Tuning

  * https://github.com/LowyShin/KnowledgeBase/wiki/ORACLETuning

## Initialize

* NLS_LANG
```
●UTF8
NLS_LANG=Japanese_Japan.AL32UTF8

●SJIS
NLS_LANG=Japanese_Japan.JA16SJIS

●EUC
NLS_LANG=Japanese_Japan.JA16EUC
```

## Useful SQL

* Japanese Traditional datetime
  * https://www.shift-the-oracle.com/sql/functions/to_date.html

```sql
SQL> select to_char(SYSDATE, 'EEDL', 'NLS_CALENDAR=''JAPANESE IMPERIAL''')
  2  from dual;
 
TO_CHAR(DATE'1900-01-01','EEDL','NLS_CALEN
------------------------------------------
明治33年1月1日 月曜日
```

* Create DDL script
```sql
select dbms_metadata.get_ddl('TABLE','TableName','Owner') from dual;
select dbms_metadata.get_ddl('Procedure','ProcedureName','Owner') from dual;
```

* Find locked SQL
```sql
select * from v$lock where block = 1;
```

* Update Join
  * http://www.mitene.or.jp/~rnk/TIPS_ORCL_UPDATE.htm
  * https://codeday.me/jp/qa/20190309/382305.html
    * 11g Versionでは使えなかった。

### Tablespace management

* See free Table space
```sql
select a.TABLESPACE_NAME, Capacity, FreeSpace, round( (FreeSpace / Capacity * 100), 2) as FreeRate
from (
    SELECT TABLESPACE_NAME, sum(BYTES) as Capacity
    FROM   DBA_DATA_FILES
    group by TABLESPACE_NAME
) a 
inner join (
    select TABLESPACE_NAME, sum(BYTES) as FreeSpace
    from DBA_FREE_SPACE
    group by TABLESPACE_NAME
) b on a.TABLESPACE_NAME = b.TABLESPACE_NAME
order by FREERATE
;

```

* Links
  * official tablespace management
    * https://docs.oracle.com/cd/E57425_01/121/ADMIN/tspaces.htm#GUID-FB734C25-BA3A-45E8-BDCE-77C668140B67
  * https://doracle.tistory.com/48
    * tablespace auto resize, manual resize
  * http://kaludin.egloos.com/v/2919398

### Table/View/Procedure/Function structure

* https://devlights.hatenablog.com/entry/20091005/p1
  * user_tables -> all_tables のようにuserをallに変えたら異なるユーザーが作成したリソースが確認できる。

### Ranking

* https://sql-oracle.com/?p=1246
```sql
SELECT stu_no,activity,score,
 RANK() OVER (ORDER BY score) score_rank
FROM student
ORDER BY score_rank;
```

* split field by delimeter character
  * https://www.shift-the-oracle.com/sql/functions/strtoken.html
```sql
CREATE OR REPLACE FUNCTION STRTOKEN(
	P_STRING VARCHAR2, P_DELIMIT VARCHAR2,
	P_POS POSITIVEN := 1, P_NTH POSITIVEN := 1,
	P_EOD VARCHAR2 := NULL)
RETURN VARCHAR2
IS
	vStartPos	PLS_INTEGER;
	vEndPos		PLS_INTEGER;
BEGIN
	IF (P_POS = 1) THEN
		vStartPos := 1;
	ELSE
		vStartPos := INSTR(P_STRING, P_DELIMIT, 1, P_POS - 1);
		IF (vStartPos = 0) THEN
			RETURN P_EOD;
		END IF;
		vStartPos := vStartPos + 1;
	END IF;
	vEndPos := INSTR(P_STRING, P_DELIMIT, vStartPos, P_NTH);
	IF (vEndPos = 0) THEN
		RETURN SUBSTR(P_STRING, vStartPos);
	END IF;
	RETURN SUBSTR(P_STRING, vStartPos, vEndPos - vStartPos);
END;
/
```

## Client

### Freeware

* Oracle Instant Client
  * https://www.oracle.com/technetwork/jp/database/database-technologies/instant-client/overview/index.html

### Shareware

* Orange Client
  * http://www.warevalley.com/solutions/orange.asp
* Toad
  * https://www.quest.com/products/toad-for-oracle/

