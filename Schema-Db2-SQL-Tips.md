This document has some handy SQL and HANDY SCRIPTS for IBM FHIR Server on DB2

## Set the Tenant for any debug query 

``` sql
SET FHIR_ADMIN.SV_TENANT_ID = <tenantIdInt>
```
Where `<tenantIdInt>` comes from `FHIR_ADMIN.TENANTS`.

Note: for non-admin users, you won't have access to the FHIR_ADMIN variable, so you need to use the `FHIR_ADMIN.set_tenant` stored procedure instead.  The following snippet uses the Tenant Name and its Key from the fhir-server-config to set the variable:
``` sql
CALL FHIR_ADMIN.set_tenant('performance8', 'REPLACEWITHREAL=');
VALUES fhir_admin.sv_tenant_id;
```

## Check STATS_TIME for TABSCHEMA, the last time of runstats 

``` sql 
SELECT TABSCHEMA || '.' || TABNAME,STATS_TIME AS TBLE
FROM SYSCAT.TABLES 
WHERE TABSCHEMA = 'FHIRDATA2';

-- Output: 
-- TBLE 						STATS_TIME
-- FHIRDATA2.PARAMETER_NAMES	2020-03-06 21:48:57.43232
```

## Check How out of date the stats are 

``` sql
SELECT DATE(stats_time) AS STATS_DATE, COUNT(*) AS NUM_TABLES
FROM SYSCAT.TABLES 
WHERE (type='T' OR (type='V' AND SUBSTR(property,13,1)='Y'))
	AND TABSCHEMA LIKE 'FHIR%'
GROUP BY date(stats_time)
ORDER BY STATS_DATE DESC
WITH UR;

-- Output: 
-- STATS_DATE	NUM_TABLES
-- 2020-03-09	13
-- 2020-03-08	26
-- 2020-03-07	9
-- 2020-03-06	955
```

## Check out the stats for Observation Table 
 
``` sql
SELECT DATE(stats_time) AS STATS_DATE, TABSCHEMA || '.' || TABNAME AS TABNAME
FROM SYSCAT.TABLES 
WHERE (type='T' OR (type='V' AND SUBSTR(property,13,1)='Y'))
	AND TABSCHEMA LIKE 'FHIRDATA2%'
	AND TABNAME LIKE 'OBSERVATION%'
ORDER BY STATS_DATE DESC
WITH UR;

-- Output: 
-- STATS_DATE		TABNAME
-- 2020-03-09	FHIRDATA2.OBSERVATION_COMPOSITES
-- 2020-03-09	FHIRDATA2.OBSERVATION_DATE_VALUES
-- 2020-03-09	FHIRDATA2.OBSERVATION_LOGICAL_RESOURCES
-- 2020-03-09	FHIRDATA2.OBSERVATION_QUANTITY_VALUES
-- 2020-03-09	FHIRDATA2.OBSERVATION_RESOURCES
-- 2020-03-09	FHIRDATA2.OBSERVATION_STR_VALUES
-- 2020-03-09	FHIRDATA2.OBSERVATION_TOKEN_VALUES
-- 2020-03-06	FHIRDATA2.OBSERVATION_LATLNG_VALUES
-- 2020-03-06	FHIRDATA2.OBSERVATION_NUMBER_VALUES
```

## Check the PROCEDURES in a specifica schema (repeat for FHIR_ADMIN too)

``` sql
select PROCSCHEMA, PROCNAME, CREATE_TIME 
from syscat.procedures WHERE PROCSCHEMA LIKE 'FHIRDATA2';

-- Output: 
-- PROCSCHEMA	PROCNAME			CREATE_TIME 
-- FHIRDATA2	ADD_RESOURCE_TYPE	2020-03-06 21:55:20.455988
-- FHIRDATA2	ADD_ANY_RESOURCE	2020-03-06 21:55:20.55413
-- FHIRDATA2	ADD_CODE_SYSTEM	2020-03-06 21:55:20.295144
-- FHIRDATA2	ADD_PARAMETER_NAME	2020-03-06 21:55:20.373326
```

## Create REORG Table script generator

``` sql
SELECT 'CALL SYSPROC.ADMIN_CMD ('''  ||  'REORG TABLE ' || TABSCHEMA || '.' || TABNAME || '''' || ');'
FROM SYSCAT.TABLES 
WHERE type='T' AND TABSCHEMA LIKE 'FHIRDATA2'
WITH UR;
```

# Create REORG INDEXES script generator

``` sql
SELECT 'CALL SYSPROC.ADMIN_CMD ('''  ||  'REORG INDEXES ALL FOR TABLE ' || TABSCHEMA || '.' || TABNAME || '''' || ');'
FROM SYSCAT.TABLES 
WHERE type='T' AND TABSCHEMA LIKE 'FHIRDATA2'
WITH UR;
```

## Create Run Stats Script Generator

```
SELECT 'CALL SYSPROC.ADMIN_CMD ('''  ||  'RUNSTATS ON TABLE ' || TABSCHEMA || '.' || TABNAME || ' WITH DISTRIBUTION AND DETAILED INDEXES ALL''' || ');'
FROM SYSCAT.TABLES 
WHERE type='T' AND TABSCHEMA LIKE 'FHIRDATA2'
WITH UR;
```

#Check when the tables for a schema were last run_stats on, and the cardinality 

Conditionally add - `AND (TIMESTAMPDIFF(16, CHAR(LASTUSED - stats_time))) > 0`

``` sql
SELECT TABSCHEMA || '.' || TABNAME AS TABLEWITHSCHEMA, (TIMESTAMPDIFF(16, CHAR(LASTUSED - stats_time))) AS DIFF_TIME, DATE(stats_time) AS RUNSTATS_TIME, DATE(LASTUSED) AS LAST_USED, CARD
FROM SYSCAT.TABLES 
WHERE type='T' 
    AND TABSCHEMA LIKE 'FHIRDATA2'
    AND CARD != 0
ORDER BY DIFF_TIME DESC, CARD DESC
WITH UR;

--
-- Output: 
-- TABLEWITHSCHEMA	DIFF_TIME RUNSTATS_TIME LAST_USED CARD
-- FHIRDATA2.OBSERVATION_TOKEN_VALUES	0	2020-03-09	2020-03-09	55639955
-- FHIRDATA2.OBSERVATION_STR_VALUES	0	2020-03-09	2020-03-09	33873940
-- FHIRDATA2.OBSERVATION_QUANTITY_VALUES	0	2020-03-09	2020-03-09	32255764
```

## Check for a given table the IDX Size 

``` sql 
SELECT INDSCHEMA || '.' || INDNAME AS TABLEWITHSCHEMA, DATE(stats_time) AS STATS_TIME, INDCARD 
FROM SYSCAT.INDEXES 
WHERE INDSCHEMA LIKE 'FHIRDATA2'
	AND TABNAME = 'OBSERVATION_TOKEN_VALUES'
ORDER BY INDCARD DESC;

-- 
-- Output: 
-- TABLEWITHSCHEMA	STATS_TIME INDCARD
-- FHIRDATA2.IDX_OBSERVATION_TOKEN_VALUES_PNCSCV	2020-03-09	11127991
-- FHIRDATA2.IDX_OBSERVATION_TOKEN_VALUES_RPS	2020-03-09	11115057
-- FHIRDATA2.PK_OBSERVATION_TOKEN_VALUES	2020-03-09	11074022
```


### Tablespace: Check the EXTENTSIZE for a tablespace

**Query**

``` sql
SELECT EXTENTSIZE FROM syscat.tablespaces WHERE tbspace = 'FHIR_TS'
```

**Result**

``` sql
EXTENTSIZE
-----------
          4
  1 record(s) selected.
```

## Schema: Check objects in a Schema

**Query**

``` sql
select substr(OWNER,1,10) as OWNER,  substr(OBJECTSCHEMA,1,14) as OBJECTSCHEMA, substr(OBJECTNAME,1,30) as OBJECTNAME, OBJECTTYPE 
from SYSIBMADM.OBJECTOWNERS 
where OBJECTSCHEMA='FHIR_ADMIN' 
with ur
```

**Result**

```
OWNER      OBJECTSCHEMA   OBJECTNAME                     OBJECTTYPE
---------- -------------- ------------------------------ ------------------------
DB2INST1   FHIR_ADMIN     FHIR_ADMIN                     SCHEMA
DB2INST1   FHIR_ADMIN     SQL200227210218285             PROCEDURE
DB2INST1   FHIR_ADMIN     TENANT_KEYS                    TABLE
  3 record(s) selected.
```

## Schema: Check Tablespace needs altering

**Query**

``` sql
SELECT varchar(tbsp_name, 30) as tbsp_name, 
  tbsp_free_pages - (tbsp_usable_pages - tbsp_page_top) AS freespaceBelowHWM
FROM TABLE(MON_GET_TABLESPACE('',-2)) AS t 
ORDER BY freespaceBelowHWM DESC
```

**Result**

```
TBSP_NAME  freespaceBelowHWM
---------- -------------- 
TSTENANT1	670080
FHIR_TS	30432
TS_TENANT5	1392
SYSCATSPACE	0
  5 record(s) selected.
```

## Schema: Check the Object Types in a Schema

**Query**

``` sql
select DISTINCT OBJECTTYPE
from SYSIBMADM.OBJECTOWNERS
where OBJECTSCHEMA in ('FHIR_ADMIN')
with ur;
```

**Result** 

``` sql
OBJECTTYPE
------------------------
DB2 PACKAGE
GLOBAL VARIABLE
INDEX
PROCEDURE
SCHEMA
SEQUENCE
TABLE
TABLE CONSTRAINT

  8 record(s) selected.
```

## Schema: Check if an object is managed in VERISON_HISTORY

**Query**

``` sql
SELECT * FROM FHIR_ADMIN.VERSION_HISTORY WHERE SCHEMA_NAME = 'FHIR_ADMIN' AND OBJECT_NAME = 'SV_TENANT_ID'
```

**Result**

``` sql
SCHEMA_NAME OBJECT_TYPE OBJECT_NAME  VERSION APPLIED
----------- ----------- ------------ ------- ----------------------------
FHIR_ADMIN  VARIABLE    SV_TENANT_ID 1       2020-02-27-21.02.17.561092
  1 record(s) selected.
```

# References
- [REORG INDEXES/TABLE command using the ADMIN_CMD procedure](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.1.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0023582.html)
- [SYSCAT.INDEXES catalog view](https://www.ibm.com/support/knowledgecenter/SSCJDQ/com.ibm.swg.im.dashdb.sql.ref.doc/doc/r0001047.html)
- [SYSCAT.TABLES catalog view](https://www.ibm.com/support/knowledgecenter/SSCJDQ/com.ibm.swg.im.dashdb.sql.ref.doc/doc/r0001063.html)
- [ADMIN_CMDs](https://www.ibm.com/support/knowledgecenter/SS6NHC/com.ibm.swg.im.dashdb.sql.rtn.doc/doc/r0052897.html?pos=2)
