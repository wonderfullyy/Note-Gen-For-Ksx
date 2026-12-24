&nbsp;

```
DECLARE
    v_adate         DATE := TO_DATE('2026-12-01', 'YYYY-MM-DD'); -- <<< 入参：改这一行
    v_day_count     NUMBER := 1;
    v_start_date_30 DATE;
    v_inserted_rows NUMBER := 0;
BEGIN
    v_start_date_30 := v_adate - 29; -- 近30天起始日期

    -- ==================== 0. 删除当日门店旧数据（幂等，可重复执行） ====================
    DELETE FROM SZH_TURNOVER_DAYS_DTL
     WHERE START_DATE = v_adate
       AND DATA_TYPE = 'STORE';

    v_inserted_rows := SQL%ROWCOUNT;
    DBMS_OUTPUT.PUT_LINE('门店旧数据删除: ' || v_inserted_rows || ' 行');

    -- ==================== 1. 插入门店分类行数据 ====================
    INSERT INTO SZH_TURNOVER_DAYS_DTL (
        REPORT_ID,
        STORE_NAME,
        STORE_CODE,
        CATEGORY_CODE,
        CATEGORY_NAME,
        START_DATE,
        END_DATE,
        BEGINNING_AMOUNT,
        ENDING_AMOUNT,
        LAST_ENDING_AMOUNT,
        AVG_INVENTORY,
        WHOLESALE_COST,
        RETAIL_COST,
        WHOLESALE_RETURN,
        RETAIL_RETURN,
        TRANSFER_IN,
        TRANSFER_OUT,
        SALES_COST,
        TURNOVER_DAYS,
        DATA_TYPE,
        CREATE_TIME,
        UPDATE_TIME
    )
    SELECT
        SEQ_SZH_TURNOVER_DAYS_DTL_ID.NEXTVAL,
        STORE_NAME,
        STORE_CODE,
        CATEGORY_CODE,
        CATEGORY_NAME,
        v_adate AS START_DATE,
        v_adate AS END_DATE,
        BEGINNING_AMOUNT,
        ENDING_AMOUNT,
        ENDING_AMOUNT AS LAST_ENDING_AMOUNT,
        (BEGINNING_AMOUNT + ENDING_AMOUNT) / 2 AS AVG_INVENTORY,
        WHOLESALE_COST,
        RETAIL_COST,
        WHOLESALE_RETURN,
        RETAIL_RETURN,
        TRANSFER_IN,
        TRANSFER_OUT,
        WHOLESALE_COST + RETAIL_COST - WHOLESALE_RETURN - RETAIL_RETURN AS SALES_COST,
        CASE
            WHEN WHOLESALE_COST + RETAIL_COST - WHOLESALE_RETURN - RETAIL_RETURN > 0
            THEN ROUND(((BEGINNING_AMOUNT + ENDING_AMOUNT) / 2) /
                  (WHOLESALE_COST + RETAIL_COST - WHOLESALE_RETURN - RETAIL_RETURN) * v_day_count, 2)
            ELSE NULL
        END AS TURNOVER_DAYS,
        'STORE' AS DATA_TYPE,
        SYSDATE,
        SYSDATE
    FROM (
        -- 获取门店分类数据
        SELECT
            S.NAME AS STORE_NAME,
            S.CODE AS STORE_CODE,
            hbg.CODE AS CATEGORY_CODE,
            hbg.NAME AS CATEGORY_NAME,
            SUM(T.QCAMT + T.QCTAX) AS BEGINNING_AMOUNT,
            SUM(T.QMAMT + T.QMTAX) AS ENDING_AMOUNT,
            SUM(T.PFAMT + T.PFTAX) AS WHOLESALE_COST,
            SUM(T.LSAMT + T.LSTAX + T.CBCYAMT + T.CBCYTAX) AS RETAIL_COST,
            SUM(T.PFTAMT + T.PFTTAX) AS WHOLESALE_RETURN,
            SUM(T.LSTAMT + T.LSTTAX) AS RETAIL_RETURN,
            SUM(T.DBJAMT + T.DBJTAX) AS TRANSFER_IN,
            SUM(T.DBCAMT + T.DBCTAX) AS TRANSFER_OUT
        FROM jxcsdrpt T
        INNER JOIN V_STORE_NORMAL S ON T.STOREGID = S.GID
        INNER JOIN ORGGOODSH G ON T.GDGID = G.GID AND S.ORGGID = G.ORGGID
        INNER JOIN STORE SORG ON G.ORGGID = SORG.GID
        INNER JOIN hbgroupentity hbge ON G.SORT LIKE hbge.entitycode || '%'
        INNER JOIN hbgroup hbg ON hbg.uuid = hbge.groupId AND hbg.TYPE = 'sort'
        WHERE SORG.CODE = '8766'
          AND S.PROPERTY = 2
          AND S.GID <> 1
          AND T.FILDATE = v_adate
        GROUP BY S.NAME, S.CODE, hbg.CODE, hbg.NAME
        HAVING SUM(T.QCAMT + T.QCTAX) > 0
            OR SUM(T.QMAMT + T.QMTAX) > 0
    );

    v_inserted_rows := SQL%ROWCOUNT;
    DBMS_OUTPUT.PUT_LINE('门店分类行插入完成: ' || v_inserted_rows || ' 行');

    -- ==================== 2. 插入门店总计行数据 ====================
    INSERT INTO SZH_TURNOVER_DAYS_DTL (
        REPORT_ID,
        STORE_NAME,
        STORE_CODE,
        CATEGORY_CODE,
        CATEGORY_NAME,
        START_DATE,
        END_DATE,
        BEGINNING_AMOUNT,
        ENDING_AMOUNT,
        LAST_ENDING_AMOUNT,
        AVG_INVENTORY,
        WHOLESALE_COST,
        RETAIL_COST,
        WHOLESALE_RETURN,
        RETAIL_RETURN,
        TRANSFER_IN,
        TRANSFER_OUT,
        SALES_COST,
        TURNOVER_DAYS,
        DATA_TYPE,
        CREATE_TIME,
        UPDATE_TIME
    )
    SELECT
        SEQ_SZH_TURNOVER_DAYS_DTL_ID.NEXTVAL,
        STORE_NAME,
        STORE_CODE,
        '000' AS CATEGORY_CODE,
        '总计' AS CATEGORY_NAME,
        v_adate AS START_DATE,
        v_adate AS END_DATE,
        TOTAL_BEGINNING AS BEGINNING_AMOUNT,
        TOTAL_ENDING AS ENDING_AMOUNT,
        TOTAL_ENDING AS LAST_ENDING_AMOUNT,
        AVG_INVENTORY,
        TOTAL_WHOLESALE_COST AS WHOLESALE_COST,
        TOTAL_RETAIL_COST AS RETAIL_COST,
        TOTAL_WHOLESALE_RETURN AS WHOLESALE_RETURN,
        TOTAL_RETAIL_RETURN AS RETAIL_RETURN,
        TOTAL_TRANSFER_IN AS TRANSFER_IN,
        TOTAL_TRANSFER_OUT AS TRANSFER_OUT,
        SALES_COST,
        CASE
            WHEN SALES_COST > 0
            THEN ROUND(AVG_INVENTORY / SALES_COST * v_day_count, 2)
            ELSE NULL
        END AS TURNOVER_DAYS,
        'STORE' AS DATA_TYPE,
        SYSDATE,
        SYSDATE
    FROM (
        -- 获取门店总计数据
        SELECT
            S.NAME AS STORE_NAME,
            S.CODE AS STORE_CODE,
            SUM(T.QCAMT + T.QCTAX) AS TOTAL_BEGINNING,
            SUM(T.QMAMT + T.QMTAX) AS TOTAL_ENDING,
            SUM(T.PFAMT + T.PFTAX) AS TOTAL_WHOLESALE_COST,
            SUM(T.LSAMT + T.LSTAX + T.CBCYAMT + T.CBCYTAX) AS TOTAL_RETAIL_COST,
            SUM(T.PFTAMT + T.PFTTAX) AS TOTAL_WHOLESALE_RETURN,
            SUM(T.LSTAMT + T.LSTTAX) AS TOTAL_RETAIL_RETURN,
            SUM(T.DBJAMT + T.DBJTAX) AS TOTAL_TRANSFER_IN,
            SUM(T.DBCAMT + T.DBCTAX) AS TOTAL_TRANSFER_OUT,
            (SUM(T.QCAMT + T.QCTAX) + SUM(T.QMAMT + T.QMTAX)) / 2 AS AVG_INVENTORY,
            SUM(T.PFAMT + T.PFTAX) + SUM(T.LSAMT + T.LSTAX + T.CBCYAMT + T.CBCYTAX)
                - SUM(T.PFTAMT + T.PFTTAX) - SUM(T.LSTAMT + T.LSTTAX) AS SALES_COST
        FROM jxcsdrpt T
        INNER JOIN V_STORE_NORMAL S ON T.STOREGID = S.GID
        INNER JOIN ORGGOODSH G ON T.GDGID = G.GID AND S.ORGGID = G.ORGGID
        INNER JOIN STORE SORG ON G.ORGGID = SORG.GID
        WHERE SORG.CODE = '8766'
          AND S.PROPERTY = 2
          AND S.GID <> 1
          AND T.FILDATE = v_adate
        GROUP BY S.NAME, S.CODE
        HAVING SUM(T.QCAMT + T.QCTAX) > 0
            OR SUM(T.QMAMT + T.QMTAX) > 0
    );

    v_inserted_rows := SQL%ROWCOUNT;
    DBMS_OUTPUT.PUT_LINE('门店总计行插入完成: ' || v_inserted_rows || ' 行');

    -- ==================== 3. 更新门店行的近30天周转天数 ====================
    -- 更新门店分类行的30天周转天数
    UPDATE SZH_TURNOVER_DAYS_DTL T
       SET THREETY_TURNOVER_DAYS = (
            SELECT ROUND(SUM(H.AVG_INVENTORY) / NULLIF(SUM(H.SALES_COST), 0), 1)
            FROM SZH_TURNOVER_DAYS_DTL H
            WHERE H.DATA_TYPE = 'STORE'
                AND H.STORE_CODE = T.STORE_CODE
                AND H.CATEGORY_CODE = T.CATEGORY_CODE
                AND H.START_DATE >= v_start_date_30
                AND H.START_DATE <= v_adate
       )
     WHERE T.DATA_TYPE = 'STORE'
       AND T.START_DATE = v_adate
       AND T.CATEGORY_CODE != '000';

    v_inserted_rows := SQL%ROWCOUNT;
    DBMS_OUTPUT.PUT_LINE('门店分类行30天周转天数更新: ' || v_inserted_rows || ' 行');

    -- 更新门店总计行的30天周转天数
    UPDATE SZH_TURNOVER_DAYS_DTL T
       SET THREETY_TURNOVER_DAYS = (
            SELECT ROUND(SUM(H.AVG_INVENTORY) / NULLIF(SUM(H.SALES_COST), 0), 1)
            FROM SZH_TURNOVER_DAYS_DTL H
            WHERE H.DATA_TYPE = 'STORE'
                AND H.STORE_CODE = T.STORE_CODE
                AND H.CATEGORY_CODE = '000'
                AND H.START_DATE >= v_start_date_30
                AND H.START_DATE <= v_adate
       )
     WHERE T.DATA_TYPE = 'STORE'
       AND T.START_DATE = v_adate
       AND T.CATEGORY_CODE = '000';

    v_inserted_rows := SQL%ROWCOUNT;
    DBMS_OUTPUT.PUT_LINE('门店总计行30天周转天数更新: ' || v_inserted_rows || ' 行');

    -- 提交事务
    COMMIT;
    DBMS_OUTPUT.PUT_LINE('门店数据执行完成，账期: ' || TO_CHAR(v_adate, 'YYYY-MM-DD'));

EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('错误: ' || SQLERRM);
        DBMS_OUTPUT.PUT_LINE('错误代码: ' || SQLCODE);
        RAISE;
END;

```

&nbsp;