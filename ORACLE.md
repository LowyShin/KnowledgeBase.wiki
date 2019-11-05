

## Useful SQL

* all table size
  * https://www.zanmai.net/blog/data/252.html
```sql
SELECT 
      a.table_name
      ,a.num_rows
      , b.MB
FROM all_tables a
      , (Select Segment_Name,Sum(bytes)/1024/1024 MB From all_segments Group By Segment_Name) b
WHERE a.table_name = b.Segment_Name
ORDER BY a.num_rows desc, b.MB desc;
```

* Update Join
  * http://www.mitene.or.jp/~rnk/TIPS_ORCL_UPDATE.htm
  * https://codeday.me/jp/qa/20190309/382305.html
    * 11g Versionでは使えなかった。
* Tablespace management
  * official tablespace management
    * https://docs.oracle.com/cd/E57425_01/121/ADMIN/tspaces.htm#GUID-FB734C25-BA3A-45E8-BDCE-77C668140B67
  * https://doracle.tistory.com/48
    * tablespace auto resize, manual resize
  * http://kaludin.egloos.com/v/2919398
* Table/View/Procedure/Function structure
  * https://devlights.hatenablog.com/entry/20091005/p1
  * user_tables -> all_tables のようにuserをallに変えたら異なるユーザーが作成したリソースが確認できる。


