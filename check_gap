# Check Apply Lag on both primary and Read-Only Standby(s):
set lines 199
col destination for A20
col STDBY_LAST_APPLIED_TIME for A30
SELECT    b.last_seq
             PRMY_LAST_FILE,
         a.applied_seq
             STDBY_LAST_APPLIED,
         (b.last_seq - a.applied_seq)
             BEHIND,
         TO_CHAR (a.last_applied_time, 'DD/MM/YYYY HH24:MI:SS')
             STDBY_LAST_APPLIED_TIME,c.dest_id,
         c.destination, d.database_mode,d.recovery_mode
    FROM (  SELECT resetlogs_id, thread#,MAX (sequence#) applied_seq,
                   MAX (next_time)     last_applied_time,
                   dest_id
              FROM gv$archived_log
             WHERE applied = 'YES'
               AND resetlogs_id = (SELECT MAX (resetlogs_id) FROM gv$archived_log)
          GROUP BY resetlogs_id, thread#, dest_id) a,
         (  SELECT resetlogs_id, thread#, MAX (sequence#) last_seq
              FROM gv$archived_log
             WHERE resetlogs_id =  (SELECT MAX (resetlogs_id) FROM gv$archived_log)
          GROUP BY resetlogs_id, thread#) b	 , 
		  (SELECT dest_id, destination
                           FROM SYS.GV_$ARCHIVE_DEST
                          WHERE TARGET = 'STANDBY') c, V$ARCHIVE_DEST_STATUS d
   WHERE     a.thread# = b.thread# 
     and a.dest_id=c.dest_id
 	and c.dest_id=d.dest_id
ORDER BY c.destination;
