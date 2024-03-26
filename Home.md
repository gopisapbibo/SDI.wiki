Welcome to the SDI wiki!
select * from m_remote_subscriptions where remote_source_name='NGIT_DCP14'
select * from M_REMOTE_SUBSCRIPTION_TRANSACTION_CONTAINERS 
SELECT * FROM "PUBLIC"."M_INIFILE_CONTENTS" WHERE FILE_NAME='indexserver.ini' or FILE_NAME='dpserver.ini';

SELECT *
FROM "SYS"."M_REMOTE_QUERY_STATISTICS"
WHERE REMOTE_STATEMENT_STATUS='FETCHING'
ORDER BY AGENT_START_TIME DESC

select * from "S4H_TO_PSC"."VT_SAPITG_UDMCASEATTR00" 
except 
select * from "SAPITG"."UDMCASEATTR00"

select * from remote_subscription_exceptions 


-- Record volume 
SELECT REMOTE_SOURCE_NAME, COLLECT_TIME AS Timestamp_Statistic_Recorded, TO_BIGINT(V1_AGENT_SCAN_ROWCOUNT) AS VOLUME_SCANNED,
TO_BIGINT(V1_AGENT_SCAN_ROWCOUNT) AS VOLUME_SENT, TO_BIGINT(V3_RECEIVER_ROWCOUNT) AS VOLUME_RECEIVED,
TO_BIGINT(V4_APPLIER_ROWCOUNT) AS VOLUME_APPLIED FROM "SAP_HANA_IM_DP"."sap.hana.im.dp.monitor.ds::HISTORY_REMOTE_SOURCE_VOLUME"
where COLLECT_TIME between TO_TIMESTAMP ('2023-02-19 01:20:00', 'YYYY-MM-DD HH24:MI:SS') 
and TO_TIMESTAMP ('2023-02-20 23:59:59', 'YYYY-MM-DD HH24:MI:SS') AND REMOTE_SOURCE_NAME LIKE 'NGIT_DCP19' 
GROUP BY REMOTE_SOURCE_NAME , COLLECT_TIME, V1_AGENT_SCAN_ROWCOUNT,V1_AGENT_SCAN_ROWCOUNT, V3_RECEIVER_ROWCOUNT, V4_APPLIER_ROWCOUNT 
ORDER BY COLLECT_TIME DESC;

---Appliers delay 
select remote_source_name, SECONDS_BETWEEN(LAT, LRT) delay from(select remote_source_name,
MAX(TO_TIMESTAMP( ( CASE WHEN STATISTIC_NAME LIKE '10016;%' THEN LEFT(STATISTIC_VALUE,19) ELSE NULL END ),'YYYY-MM-DD HH24:MI:SS')) 
AS LRT,MAX(TO_TIMESTAMP( ( CASE WHEN STATISTIC_NAME LIKE '10018;%' THEN LEFT(STATISTIC_VALUE,19) ELSE NULL END ),'YYYY-MM-DD HH24:MI:SS')) 
AS LAT from m_remote_source_statistics where component<>'ADAPTER' and (statistic_name like '10016;%' or statistic_name like '10018;%')
group by remote_source_name)
where lrt is not null and lat is not null order by 2 desc;

Agents connects to remote source :-
SELECT RS.ADAPTER_NAME,RS.REMOTE_SOURCE_NAME,RS.REMOTE_SOURCE_OID,A.AGENT_NAME, AG.AGENT_GROUP_NAME,
MRS.AGENT_NAME, M.AGENT_STATUS from SYS.REMOTE_SOURCES_ RS LEFT OUTER JOIN SYS.AGENTS_ A ON RS.AGENT_OID=A.AGENT_OID 
left join SYS.AGENT_GROUPS_ AG ON RS.AGENT_OID=AG.AGENT_GROUP_OID  left join SYS.M_REMOTE_SOURCES_ MRS ON RS.REMOTE_SOURCE_OID=MRS.REMOTE_SOURCE_OID 
left join SYS.M_AGENTS_ M ON M.AGENT_NAME=MRS.AGENT_NAME  left join SYS.AGENTS_ MA ON MA.AGENT_NAME=MRS.AGENT_NAME WHERE RS.AGENT_OID >= 0;


select * from SYS.REMOTE_SOURCES_;
select * from SYS.AGENTS_;
select * from SYS.AGENT_GROUPS_;
select * from SYS.M_REMOTE_SOURCES_;
select * from SYS.M_AGENTS_;

ZSD_R_LOG_SER_CALL
-------- NGQ Reresh calls time ------
select count(*) from "SAPITG"."ZLOG_SER_CALL" where  to_date(time_in) = Add_days (current_date,-3)
and SECONDS_BETWEEN(to_timestamp(time_in),to_timestamp(time_out))  >= 10

-------cancel task ----
CANCEL TASK 145172 WAIT 0

----- Record count in DCP and PSC ----
select D.TABLE_NAME,D.RECORD_COUNT AS DCP,P.RECORD_COUNT AS PSC,D.RECORD_COUNT-P.RECORD_COUNT as Difference from M_TABLES D inner join "GINFOSYS"."NGIT_DCP18_SYS.M_TABLES" P
on D.TABLE_NAME = P.TABLE_NAME
where P.TABLE_NAME 
in('A9BJ')
--------
Remote source suspend 
ALTER REMOTE SOURCE  NGIT_DEV SUSPEND CAPTURE
ALTER REMOTE SOURCE  NGIT_DEV SUSPEND DISTRIBUTION 
ALTER REMOTE SOURCE  NGIT_DEV RESUME CAPTURE
ALTER REMOTE SOURCE  NGIT_DEV RESUME DISTRIBUTION

------------
Column count for tables 
SELECT table_name,max(position) FROM sys.table_columns where table_name in('FPLT')
group by table_name
--------------------
select remote_source_name, sum(size) from remote_subscription_data_containers group by remote_source_name

remote_subscription_data_containers

______________
GRANT CREATE VIRTUAL TABLE, CREATE REMOTE SUBSCRIPTION ON REMOTE SOURCE "Remote source" to _SYS_REPO;

GRANT CREATE VIRTUAL TABLE, CREATE REMOTE SUBSCRIPTION ON REMOTE SOURCE "Remote source" to _SYS_REPO;
These two privileges are required to respectively generate the virtual tables for replication tasks, and to generate the remote subscriptions for real time replication tasks and flowgraphs.
GRANT SELECT, INSERT, UPDATE, DELETE, EXECUTE ON SCHEMA "<schema_name>" TO _SYS_REPO WITH GRANT OPTION;
These privileges would be used for the replication task or flowgraph to access existing database objects in a certain schema.


--------------------------------------
Tables list:- 

select substr_before (table_name,'"') as tables_list from (select substr_after(REMOTE_SUBSCRIPTION,'."') as table_name from m_remote_subscriptions where state ='APPLY_CHANGE_DATA') 

-----------------

SELECT *
FROM "SYS"."M_REMOTE_QUERY_STATISTICS"
WHERE REMOTE_STATEMENT_STATUS='FETCHING'
---------------------
SELECT P_HADP19_SCAN_NUMBER,
COUNT(*) AS "Records in one scan_number",
MAX(P_HADP19_TRANS_TIME),current_timestamp
FROM "GINFOSYS"."NGIT_DCP18_SAPITG.P_HADP19_TRIGGER_QUEUE"
GROUP BY P_HADP19_SCAN_NUMBER ORDER BY P_HADP19_SCAN_NUMBER;
------------------------
SELECT P_HADP20_SCAN_NUMBER,
COUNT(*) AS "Records in one scan_number",
MAX(P_HADP20_TRANS_TIME)
FROM "GINFOSYS"."NGIT_DCP32_SAPITG.P_HADP20_TRIGGER_QUEUE"
GROUP BY P_HADP20_SCAN_NUMBER ORDER BY P_HADP20_SCAN_NUMBER;

