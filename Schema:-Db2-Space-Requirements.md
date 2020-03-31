# DB2 Space Requirements for the IBM FHIR Server Schema

This page is intended as a guide to provide an APPROXIMATION of the space requirements. The following document outlines how to calculate the space requirements for the IBM FHIR Server and the corresponding FHIR Resources. 

At the start, the FHIR database is formed of the database catalog `SYSCATSPACE`, the default tempspace `TEMPSPACE1`, the default userspace `USERSPACE1` and the `SYSTOOLSPACE`.

The admin `FHIR_ADMIN` and data schemas are deployed to the default tablespace - `FHIR_TS`. Each Tenant is assigned a unique partition and tablespace.

## Space Calculation
| SQL Object | Size | Multiplier | Cost |
|------------|------:|:------------:|-----:|
| Base Database | 250M | 1 | 250M |
| Base Catalog | 300M | 1 | 300M |
| Incremental Catalog | 100M | x Each Data Schema | `*` |
| Tablespace: `FHIR_TS` <br> Admin Data Defintion | 900M-1000M | 1 | 1 |
| Tablespace: `FHIR_TS` <br> Schema Data Defintion | 900M-1000M | x Each Additional Data Schema | `*` |
| Tenant Data: <br> Tablespace and Partition - `TS_TENANTX` | 900M-1000M | x Each Data Schema | `*` |
| **Tenant Data** | | | |
| **Resource** | .5K (5K uncompressed) (10x compression rate) | x Each Resource | * |
| **Resource Index** | 2K | x Each Resource | * |
| **Parameters Values Table and Index:**  | | |
| Type: NUMBER | 3K-5K | x Each Parameter Value Extracted | * |
| Type: QUANTITY | 3K | x Each Parameter Value Extracted | * |
| Type: DATE | 2.5K | x Each Parameter Value Extracted | * |
| Type: STRING | 1K | x Each Parameter Value Extracted | * |
| Type: TOKEN | 1K | x Each Parameter Value Extracted | * |
| Type: COMPOSITES | 2K | x Each Parameter Value Extracted | * |
| Type: LOCATION LAT/LNG | 2K | x Each Parameter Value Extracted | * |
| **Transaction Log** | Resource(Data,Index) + SUM(Parameter Value Extracted) | x Total Concurrent Transactions and Resources | * |

The resource is compressed into a `data` blob on disk. The compression rate is at best 10x. 

## Scripts used to Calculate Space
The following scripts are used to calculate:

### Count the Number of Resources per Type 

``` sql
SET FHIR_ADMIN.SV_TENANT_ID = 1;
SELECT RT.RESOURCE_TYPE, RT.RESOURCE_TYPE_ID, COUNT(LR.RESOURCE_TYPE_ID) AS CNT
FROM FHIRDATA.RESOURCE_TYPES RT LEFT OUTER JOIN FHIRDATA.LOGICAL_RESOURCES LR
ON LR.RESOURCE_TYPE_ID = RT.RESOURCE_TYPE_ID
GROUP BY RT.RESOURCE_TYPE, RT.RESOURCE_TYPE_ID 
ORDER BY CNT DESC;
```

### Calculate the Table Size (without Indices)

``` sql
SET FHIR_ADMIN.SV_TENANT_ID = 1;
SELECT TABNAME, DECIMAL((SUM(DATA_OBJECT_P_SIZE) + SUM(LONG_OBJECT_P_SIZE)+
    SUM(LOB_OBJECT_P_SIZE)+ SUM(XML_OBJECT_P_SIZE))/1024,12,2) AS SIZE_MB
FROM SYSIBMADM.ADMINTABINFO 
WHERE TABSCHEMA='FHIRDATA'
GROUP BY TABNAME
ORDER BY SIZE_MB DESC;
```

Note, add [INDEX_OBJECT_P_SIZE](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.1.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0052897.html) for indices.

### Calculate Each Index Size for Each Table

``` sql
SET FHIR_ADMIN.SV_TENANT_ID = 1;
SELECT TRIM(SUBSTR( IDX.TABNAME, 1,80)) as TABNAME, IDX.INDNAME,
    DECIMAL(SUM(IDX.NLEAF)/( 1024 / (TBSP.PAGESIZE/1024)),12,2) as IDX_MB 
FROM SYSCAT.INDEXES IDX, SYSCAT.TABLES TABLES , SYSCAT.TABLESPACES TBSP 
where 
   IDX.TABSCHEMA = 'FHIRDATA' and IDX.TABNAME=TABLES.TABNAME 
   and IDX.TABSCHEMA=TABLES.TABSCHEMA
GROUP BY 
   IDX.TABNAME, IDX.INDNAME, TBSP.PAGESIZE
ORDER BY IDX_MB DESC WITH UR;
```


### Calculate Size for All Indices on Table

``` sql
SET FHIR_ADMIN.SV_TENANT_ID = 1;
SELECT TRIM(SUBSTR( IDX.TABNAME, 1,80)) as TABNAME,
    DECIMAL(SUM(IDX.NLEAF)/( 1024 / (TBSP.PAGESIZE/1024)),12,2) as IDX_MB 
FROM SYSCAT.INDEXES IDX, SYSCAT.TABLES TABLES , SYSCAT.TABLESPACES TBSP 
where 
   IDX.TABSCHEMA = 'FHIRDATA' and IDX.TABNAME=TABLES.TABNAME 
   and IDX.TABSCHEMA=TABLES.TABSCHEMA
GROUP BY 
   IDX.TABNAME, TBSP.PAGESIZE
ORDER BY IDX_MB DESC WITH UR;
```

### Calculate Row costs in Bytes per Value Table

``` sql
SET FHIR_ADMIN.SV_TENANT_ID = 1;
SELECT substr(ALL_TABS.TABNAME,1,80) AS TABNAME, 
CASE 
	WHEN ALL_TABS.CARD = 0 THEN 0
	ELSE ALL_TABS.IDX_MB*1024*1024/ALL_TABS.CARD
END AS BYTES_COST_PER_SEARCH_PARAMETER_VALUE
FROM (SELECT ALL_TABLES.*, CASE
 	WHEN (LENGTH(ALL_TABLES.TABNAME_I) - LENGTH(REPLACE(ALL_TABLES.TABNAME_I, '_', ''))) = 2
	THEN 'RESOURCE_TABLE'
    ELSE 'GLOBAL_TABLE'
    END
 AS TABLE_TYPE
FROM (
	SELECT * 
	FROM (
			SELECT TRIM(SUBSTR( IDX.TABNAME, 1,80)) as TABNAME_I,
	    		DECIMAL(SUM(IDX.NLEAF)/( 1024/(TBSP.PAGESIZE/1024)),12,2) as IDX_MB 
			FROM SYSCAT.INDEXES IDX, SYSCAT.TABLES TABLES, SYSCAT.TABLESPACES TBSP 
			where IDX.TABSCHEMA = 'FHIRDATA' and IDX.TABNAME=TABLES.TABNAME 
	   			and IDX.TABSCHEMA=TABLES.TABSCHEMA
			GROUP BY IDX.TABNAME, TBSP.PAGESIZE
			ORDER BY IDX_MB DESC WITH UR
		) IDX_W_MB, 
		(
			SELECT TABLES.CARD, TABLES.TABSCHEMA, TABLES.TABNAME 
			FROM SYSCAT.TABLES TABLES 
			WHERE TABLES.TABSCHEMA = 'FHIRDATA'
			ORDER BY TABLES.CARD DESC WITH UR
		) CARD_TABS 
	WHERE CARD_TABS.TABNAME = IDX_W_MB.TABNAME_I) ALL_TABLES
) ALL_TABS
ORDER BY BYTES_COST_PER_SEARCH_PARAMETER_VALUE DESC;
```

### Get the Actual Tablespace Size

``` sql
SELECT TRIM(T.tbspace) AS TBSPACE, U.TBSP_ID, U.TBSP_TOTAL_PAGES, 
    CAST(U.TBSP_TOTAL_SIZE_KB / 1000.0 AS DEC(10,2)) AS TOTAL_SIZE
FROM SYSIBMADM.TBSP_UTILIZATION U 
INNER JOIN SYSCAT.TABLESPACES T 
ON (U.TBSP_ID = T.tbspaceid)
```

### Check Transaction Log Size

``` sql
select total_log_used_kb/1024/1024 AS USED_GB,
    total_log_available_kb/1024/1024 AS AVAILABLE_GB 
from sysibmadm.log_utilization;
```

**Links**
- [Db2 11.5: Space requirements for Indices](https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.5.0/com.ibm.db2.luw.admin.dbobj.doc/doc/c0004929.html)
- [Db2 11.5: Space requirements for Tables](https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.5.0/com.ibm.db2.luw.admin.dbobj.doc/doc/c0052385.html)
- [DB2 Administrative SQL Cookbook: Listing all Objects in a Schema](https://datageek.blog/en/2016/03/03/db2-administrative-sql-cookbook-listing-all-objects-in-a-schema/)