### 如何获取以GB为单位的mysql表大小
[参考：https://www.codenong.com/15715487/](https://www.codenong.com/15715487/)
```
SELECT table_schema, 
			 table_name,
       CONCAT(ROUND(table_rows / 1000000, 2), 'M')                                    ROWS_SIZE,
       CONCAT(ROUND(data_length / ( 1024 * 1024 * 1024 ), 2), 'G')                    DATA_SIZE,
       CONCAT(ROUND(index_length / ( 1024 * 1024 * 1024 ), 2), 'G')                   IDX_SIZE,
       CONCAT(ROUND(( data_length + index_length ) / ( 1024 * 1024 * 1024 ), 2), 'G') TOTAL_SIZE,
       ROUND(index_length / data_length, 2)                                           IDXFRAC,
			 ENGINE,
			 TABLE_ROWS,
       DATA_LENGTH,
			 MAX_DATA_LENGTH,
			 DATA_FREE
FROM   information_schema.TABLES
WHERE table_schema = 'mid'
ORDER  BY data_length + index_length DESC
LIMIT  10;
```