## -- 查表定义

```
SELECT * FROM  HBREPORTDEFINE
WHERE TEMPLATE LIKE '%STKOUTBCK%'
```

&nbsp;

## -- 查表来源

```
SELECT DISTINCT OWNER,
NAME,
TYPE
FROM ALL_DEPENDENCIES
WHERE REFERENCED_NAME = 'STKINBCK'
AND TYPE IN('PROCEDURE','FUNCTION','PACKAGE','PACKAGE BODY');
```

&nbsp;

## -- 查表包含在哪些过程、函数等内容中

```
SELECT OWNER, NAME, TYPE, LINE, TEXT
FROM ALL_SOURCE
WHERE UPPER(TEXT) LIKE '%SZH_TURNOVER_DAYS_DTL%'
  AND TYPE IN ('PROCEDURE', 'FUNCTION', 'PACKAGE', 'PACKAGE BODY')
ORDER BY OWNER, NAME, LINE;
```

&nbsp;

## -- 查表大小

```
SELECT 
    owner,
    segment_name AS table_name,
    ROUND(SUM(bytes) / 1024 / 1024, 2) AS size_mb
FROM 
    dba_segments
WHERE 
    segment_type = 'TABLE'
GROUP BY 
    owner, segment_name
ORDER BY 
    size_mb DESC;
```

&nbsp;

&nbsp;

## -- 查字段定义

```
SELECT moduleId "模块", ftable "表", tableName "表名", field "字段", fieldName "字段名称"
FROM (
SELECT a.moduleId, a.FName ftable, a.Ftitle tableName, b.FName field, b.Ftitle fieldName
FROM hbschematable a
JOIN hbschemacolumn b ON b.FTable = a.FName
LEFT JOIN HBCUSTOMFIELD c ON c.TableName = a.FName
UNION all
SELECT a.moduleId, a.FName ftable, a.Ftitle tableName, b.FieldName field, b.FieldCaption fieldName
FROM hbschematable a
JOIN HBCUSTOMFIELD b ON UPPER(b.TableName) = UPPER(a.FName)
) a
--WHERE UPPER(ftable) = 'STORE'
WHERE a.FIELD LIKE 'ksx_%'
```

&nbsp;

&nbsp;

## -- 查执行计划

```
EXPLAIN PLAN FOR 语句
+
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
```

&nbsp;

&nbsp;

## -- 查调用报表API次数

```
Select hb.Caption "报表名称",
f.fname "数据源名",
count(*) "执行次数",
round(min((t.Endtime - t.Starttime) * 24.00 * 60 * 60),2) "最小执行时间(秒)",
round(avg((t.Endtime - t.Starttime) * 24.00 * 60 * 60),2) "平均执行时间(秒)",
round(max((t.Endtime - t.Starttime) * 24.00 * 60 * 60),2) "最大执行时间(秒)"
From Reportoperatelog t, Hbreportdefine hb,HBREPORTDEFINEPUBLISH e,HBDATASOURCE f
Where t.Reportid = hb.Id
  And hb.id = e.id and e.datasourceuuid = f.uuid
  And t.Endtime Is Not Null
  And t.Action = 'api_search'
  And t.Starttime >= trunc(sysdate)-1
  and t.Starttime < trunc(sysdate)+1
group by hb.Caption, f.fname
-- having round(avg((t.Endtime - t.Starttime) * 24.00 * 60 * 60),2) > 30
order by 5 desc;
```

&nbsp;