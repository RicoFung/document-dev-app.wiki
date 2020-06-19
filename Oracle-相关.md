```
--查看锁表进程SQL语句1： 
select sess.sid, 
    sess.serial#, 
    lo.oracle_username, 
    lo.os_user_name, 
    ao.object_name, 
    lo.locked_mode 
    from v$locked_object lo, 
    dba_objects ao, 
    v$session sess 
where ao.object_id = lo.object_id and lo.session_id = sess.sid; 

--查看锁表进程SQL语句2： 
select * from v$session t1, v$locked_object t2 where t1.sid = t2.SESSION_ID; 

select * from dba_objects where object_name like 'TMPP_STK_PL_CHK_DT_0A'

select 'alter system kill session '''||SID||','||SERIAL#||''';' from V$session where SID in ( select sid from v$enqueue_lock t where t.type='TO' and id1='108764' )

--杀掉锁表进程： 
--如有記錄則表示有lock，記錄下SID和serial# ，將記錄的ID替換下面的738,1429，即可解除LOCK 
alter system kill session '1854,38775'; 
```
```
-- 创建JOB
BEGIN
DBMS_SCHEDULER.CREATE_JOB(
job_name => 'auot_refresh_mview_job',
job_type => 'STORED_PROCEDURE',
job_action => 'scott.auto_refresh_mview_job_proc',
start_date => SYSDATE,
repeat_interval => 'FREQ=DAILY; BYHOUR=12,19',
enabled => TRUE,
comments => 'Refresh materialized view mv_emp'
);
END;

-- 查询JOB
select job_name, 
        job_action,
        repeat_interval,
        comments,
        state,
        last_run_duration,
        max_run_duration,
        run_count,
        failure_count 
        from user_scheduler_jobs
 --where state = 'SCHEDULED'       
 order by job_name;

-- 删除scheduler对象的方法
BEGIN
DBMS_SCHEDULER.DROP_JOB(
job_name => 'auot_refresh_mview_job'
);
END;
```
``` 
-- job 启用
 begin
 dbms_scheduler.enable('refresh_pos_sale_for_month_job');
 end;

-- job 运行
 begin
 dbms_scheduler.run_job('refresh_pos_sale_for_month_job',TRUE); -- true代表同步执行
 end;
```

```
-- 修改连接数
alter system set processes = 500 scope = spfile;
alter system set sessions = 784 scope = spfile;
alter system set open_cursors = 4000 scope = spfile;
alter system set cursor_sharing = 'SIMILAR' scope = spfile;
alter system set session_cached_cursors = 100 scope = spfile;
```