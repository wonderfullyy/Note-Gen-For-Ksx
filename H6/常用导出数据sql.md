KC05为基础，导出对应库龄、大类、金额

```
WITH KL AS (
	SELECT
		s.CODE AS "门店代码",
		s.NAME AS "门店名称",
		g.gid AS "商品id",
		g.code AS "商品代码",
		g.NAME AS "商品名称",
		r.invamt AS "昨日期末库存金额",
		CASE
	        WHEN r.avesalethreem <= 0 THEN NULL
	        ELSE ROUND(r.invqty / NULLIF(r.avesalethreem, 0), 2)
	    END AS "库龄"
	--	CASE 
	--	    WHEN r.avesalethreem <= 0 THEN GREATEST(0, r.invqty)
	--	    ELSE GREATEST(0, ROUND((r.invqty / NULLIF(r.avesalethreem, 0) - 2) * r.avesalethreem))
	--	END 
	--	* 
	--	CASE 
	--	    WHEN r.invamt = 0 THEN 0
	--	    ELSE ROUND(r.invamt / NULLIF(r.invqty, 0), 3) 
	--	END 
	--	AS "超期高库龄库存金额"
	FROM
		std_refinfo r
		left JOIN goods g ON r.gdgid = g.gid
		left JOIN store s ON s.gid = r.STOREGID
		left JOIN area a ON a.code = s.area
	WHERE
	1=1
	AND s.property = 2
	AND s.busdate <= to_date('2026-06-01', 'yyyy-MM-dd')
)
SELECT 
k.门店代码 , k.门店名称, hvg.ASCODE 大类代码, hvg.ASNAME 大类名称, 
sum(k.昨日期末库存金额)  AS "昨日期末库存金额"
FROM 
KL K JOIN H4V_GOODSSORT hvg 
ON K."商品id" = hvg.GID 
WHERE k.库龄 >= 61 
AND k.库龄 <= 90 
GROUP BY 
k.门店代码, k.门店名称, hvg.ASCODE ,hvg.ASNAME
ORDER BY k.门店代码, hvg.ASCODE
```

&nbsp;

&nbsp;

MD01为基础，查门店商品挂了几个货架位

```
    SELECT g.code gdcode, g.name gdname, s.code stcode, s.name stname, COUNT(*) AS cnt
    FROM DlyStoreSlotGoods ds
    INNER JOIN goods g ON ds.skuid = g.code
    INNER JOIN store s ON ds.storegid = s.gid
    GROUP BY g.code,g.name, s.code,s.name
    ORDER BY COUNT(*) DESC
```

&nbsp;

&nbsp;

QD10为基础，筛开业日期、sku、门店商品状态，按某分组得出的门店进销存数据

```
select 
    t.fildate,
    s.alcscm,
    g.code,
    count(distinct case when t.qmqty > 0 then s.gid end) as "期末库存大于0的门店数"
    count(distinct s.gid) as "总门店数"
from ods_h6.JXCSDRPT t
join ods_h6.goods g
    on t.gdgid = g.gid
join ods_h6.store s
    on s.gid = t.storegid
join ods_h6.GDSTORE gd
on gd.gdgid = t.gdgid 
and gd.storegid = t.storegid
where 
	gd.busgate = '7000022'
    and t.fildate >= '2026-09-01 00:00:00.000'
    and t.fildate <= '2026-09-20 00:00:00.000'
    and s.busdate < '2026-08-01 00:00:00.000'
and g.code
in
(	
'1400875'
)
group by 
    t.fildate,
    s.alcscm,
    g.code
```

&nbsp;

&nbsp;

QD10为基础，查库存金额（期末库存金额）、销售金额（各部分结合）

```
SELECT
T.FILDATE 日期,
S.CODE 门店代码,
S.NAME 门店名称,
G.CODE 商品代码,
G.NAME 商品名称,
SUM(COALESCE(t.qcqty, 0)) AS 期初数量,
SUM(T.LSQTY + T.CBCYQTY) 零售数量,
SUM(T.LSTQTY) 零售退数量,
SUM(T.PFQTY) 批发数量,
SUM(T.PFTQTY) 批发退数量,
SUM(COALESCE(t.qmqty, 0)) AS 期末数量,
SUM(COALESCE(t.qcamt, 0) + COALESCE(t.qctax, 0)) AS 期初金额,
SUM(T.LSAMT + T.LSTAX + T.CBCYAMT + T.CBCYTAX) 零售成本,
SUM(T.LSTAMT + T.LSTTAX) 零售退成本,
SUM(T.PFAMT + T.PFTAX) 批发成本,
SUM(T.PFTAMT + T.PFTTAX) 批发退成本,
SUM(T.LSREALAMT + T.LSREALTAX) 零售金额,
SUM(T.LSTREALAMT + T.LSTREALTAX) 零售退金额,
SUM(T.PFREALAMT + T.PFREALTAX) 批发金额,
SUM(T.PFTREALAMT + T.PFTREALTAX) 批发退金额,
SUM(COALESCE(t.qmamt, 0) + COALESCE(t.qmtax, 0)) AS 期末金额,
G.GID
FROM JXCSDRPT T
INNER JOIN V_STORE_NORMAL S ON T.STOREGID = S.GID
INNER JOIN ORGGOODSH G ON T.GDGID = G.GID AND S.ORGGID = G.ORGGID
--INNER JOIN H4V_GOODSSORT HSN ON T.GDGID = HSN.GID
WHERE T.FILDATE >= TO_DATE('2026-05-07', 'YYYY-MM-DD')
AND T.FILDATE < TO_DATE('2026-05-11', 'YYYY-MM-DD')
--AND S.CODE IN (
   'S218'
)
AND G.CODE in (
   '1500179'
)
GROUP BY 
T.FILDATE,
S.CODE,
S.NAME,
G.CODE,
G.NAME,
G.GID
```

&nbsp;