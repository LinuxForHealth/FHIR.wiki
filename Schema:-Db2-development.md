# Schema: Db2 development - How-to

This document helps guide developers get up and running with the IBM FHIR Server and Db2. 

# Using a Local Docker Container

Use the following dockerfile from this folder [build](https://github.com/IBM/FHIR/blob/master/build/docker/db2/Dockerfile). 

``` shell
docker build -t fhirdb Dockerfile --squash
```

If you create the Db2 container without the above Dockerfile, please be sure to do the following: 

1. Add the trial license.
```
/opt/ibm/db2/V11.5/adm/db2licm -a /var/db2/db2trial.lic
```
2. Update the Instance Memory Configuration
```
su - db2inst1 -c "db2 update dbm cfg using INSTANCE_MEMORY AUTOMATIC"
```
3. Create the Db2 database with 32K pagesize
```
su - db2inst1 -c "db2 CREATE DB FHIRDB using codeset UTF-8 territory us PAGESIZE 32768"
```
4. Add a Db2 user
```
groupadd -g 1002 fhir && \
    useradd -u 1002 -g fhir -M -d /database/config/fhirserver fhirserver && \
    echo "change-password" | passwd --stdin fhirserver
su - db2inst1 -c "db2 \"connect to fhirdb\" && db2 \"grant connect on database TO USER fhirserver\""
```

# Using a Remote Service

Refer to [IBM FHIR Server - Setup for IBM Db2 on Cloud](https://ibm.github.io/FHIR/guides/DB2OnCloudSetup) to guide the setup and configuration of the fhir-server-config.json so your IBM FHIR Server is able to connect.

# Setting up your Database

Refer to the readme.md in [fhir-persistence-schema](https://github.com/IBM/FHIR/blob/master/fhir-persistence-schema/README.md)

You need to each of the following: 
1. [Create new schema](https://github.com/IBM/FHIR/blob/master/fhir-persistence-schema/README.md#create-new-schema)
1. [Deploy new schema](https://github.com/IBM/FHIR/blob/master/fhir-persistence-schema/README.md#deploy-new-schema)
1. [Add Tenant](https://github.com/IBM/FHIR/blob/master/fhir-persistence-schema/README.md#add-a-new-tenant-eg-default) 
    - Be sure to store the output of this command as it is a one time generated key.
1. [Configure Tenant-Key](https://github.com/IBM/FHIR/blob/master/fhir-persistence-schema/README.md#configure-tenant-key-example)
1. Restart your IBM FHIR Server to ensure the new configurations are picked up

# Gotchas

The following sections outline common problems and techniques to develop with the IBM FHIR Server and Db2. 

## Db2 Multitenant: Using TENANT_ID in a Query
Uses the Tenant Id and the Key to get the Variable and set it

``` sql
CALL FHIR_ADMIN.set_tenant('performance8', 'REPLACEWITHREAL=');
VALUES fhir_admin.sv_tenant_id;
```

See more queries at [IBM FHIR Server Wiki - Schema: Db2 SQL Tips](https://github.com/IBM/FHIR/wiki/Schema:-Db2-SQL-Tips)

## Db2 Container using Bash

Login to the local db2 container and run queries. 

``` shell
docker exec -ti fhirdb bash -c "su - db2inst1"
db2 connect to fhirdb
```

## Db2 Testing/Diagnosing Quieries

Setup the Explain Tables one time

``` shell
db2 connect to fhirdb
db2 -tf /opt/ibm/db2/V11.5/misc/EXPLAIN.DDL
```

Run the Db2 Advisor. Replace the `-s` statement and run the query, and review the output for recommendations. Run multiple times. 

``` shell 
db2advis -db fhirdb -s "
SELECT R.RESOURCE_ID, R.LOGICAL_RESOURCE_ID, R.VERSION_ID, R.LAST_UPDATED, R.IS_DELETED, LR.LOGICAL_ID
         FROM ( SELECT LOGICAL_ID, LOGICAL_RESOURCE_ID, CURRENT_RESOURCE_ID
             FROM FHIRDATA.Device_LOGICAL_RESOURCES ILR
             WHERE ILR.LOGICAL_ID IN ( ? ))  LR JOIN ( SELECT *
             FROM FHIRDATA.Device_RESOURCES IR
             WHERE ((LAST_UPDATED = ?))) R ON R.LOGICAL_RESOURCE_ID=LR.LOGICAL_RESOURCE_ID AND R.RESOURCE_ID = LR.CURRENT_RESOURCE_ID AND R.IS_DELETED <> 'Y'
             ;" -n FHIRDATA
```

## Db2 Container needs a Restart: SQLCODE=-289, SQLSTATE=57011

If you hit a memory constrained situation, you see the above SQL Code and State - check your memory on your system, and boost your docker resources if needed (and restart docker). 

## Db2 Container needs a Restart: SQLCODE=-930, SQLSTATE=57011
The defaults on IBM Cloud is a small package cache size, once you run this the first transaction may fail, and then the cache should be fine. 

-- When this parameter is set to -1, the value used to calculate the 
-- page allocation is eight times the value specified for the maxappls 
-- configuration parameter. The exception to this occurs if eight times 
-- maxappls is less than 32. 
-- In this situation, the default value of -1 will set pckcachesz to 32.

```
SELECT * FROM SYSIBMADM.DBCFG WHERE NAME='pckcachesz';
CALL SYSPROC.ADMIN_CMD ('update db cfg for bludb using pckcachesz 3000 AUTOMATIC');
SELECT * FROM SYSIBMADM.DBCFG WHERE NAME='pckcachesz';
```

-- https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.sql.rtn.doc/doc/r0052903.html
```
  SELECT FACILITY, RECTYPE, TIMESTAMP, IMPACT, SUBSTR(MSG,1, 50) AS MSG 
  FROM TABLE (PD_GET_DIAG_HIST( 'MAIN', 'E', '', NULL, 
    NULL ) ) AS T ;
```


If you see "[SQL0930N There is not enough storage available to process the statement.](https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.5.0/com.ibm.db2.luw.messages.sql.doc/com.ibm.db2.luw.messages.sql.doc-gentopic4.html#sql0930n)", it's an indication that you need to restart the container. 

db2 "SELECT DISTINCT TABSCHEMA FROM SYSCAT.TABLES;"

Most likely you have built or created a db2 instance without the right memory allocation or trial license. 

```
# Set the instance_memory and enable to 90 days trail license to avoid memory allocation failures.
#/opt/ibm/db2/V11.5/adm/db2licm -r db2dec && /opt/ibm/db2/V11.5/adm/db2licm -a /var/db2/db2trial.lic
echo “Adding the 90-day trial license...”
/opt/ibm/db2/V11.5/adm/db2licm -a /var/db2/db2trial.lic
```

## Db2 Poor Query Performance: Reorg and Run Stats

If you need to reorg and runstats on the local db2, you should refer to the [guide](http://www.dbatodba.com/db2/how-to-do/how-to-run-reorg-reorgchk-and-runstat-on-all-tables-in-a-database) which provides some handy scripts for executing across all tables. 

## Db2 SSL Port not set

```
[4/22/20 15:58:32:330 IST] 0000025c com.ibm.fhir.persistence.jdbc.dao.impl.FHIRDbDAOImpl         E Failure acquiring connection for datasource: jdbc/fhirProxyDataSource [probeId=a-e9-91-2a-b3061cec-5295-437f-8678-d4f50a4277a1]
java.sql.SQLNonTransientException: [jcc][t4][2030][11211][4.26.14] A communication error occurred during operations on the connection's underlying socket, socket input stream, 
or socket output stream.  Error location: Reply.fill() - socketInputStream.read (-1).  Message: Remote host closed connection during handshake. ERRORCODE=-4499, SQLSTATE=08001 DSRA0010E: SQL State = 08001, Error Code = -4,499
	at com.ibm.db2.jcc.am.b7.a(b7.java:338)
```

Check the fhir-server-config.json for port 50000 or 50001

You may have to import the certificate. Be sure to select yes

```
openssl s_client -connect mydb:443 2>&1 < /dev/null | sed -n '/-----BEGIN/,/-----END/p' > inter.arm
keytool -import -alias my-db2-server -file inter.arm -keystore resources/security/fhirTruststore.jks -trustcacerts
```

## Db2 SSL Truststore missing certificates

```
[4/22/20 16:26:27:613 IST] 00000041 com.ibm.ws.logging.internal.impl.IncidentImpl                I FFDC1015I: An FFDC Incident has been created: "com.ibm.db2.jcc.am.DisconnectNonTransientConnectionException: [jcc][t4][2030][11211][4.26.14] A communication error occurred during operations on the connection's underlying socket, socket input stream, 
or socket output stream.  Error location: Reply.fill() - socketInputStream.read (-1).  Message: com.ibm.jsse2.util.h: PKIX path building failed: com.ibm.security.cert.IBMCertPathBuilderException: unable to find valid certification path to requested target. ERRORCODE=-4499, SQLSTATE=08001 com.ibm.ws.rsadapter.impl.DatabaseHelper 1298" at ffdc_20.04.22_16.26.27.0.log
```

Make sure your truststore has the intermediate certificates for your Db2 instance. 

If you are using docker, set the environment variable `SEC_TLS_TRUSTDEFAULTCERTS=true`

## Db2 Check Credentials
If you suspect a specific set of tables are missing or have invalid credentials, look for the RESOURCE and the PATIENT. 

``` sql
SELECT
    *
FROM
    SYSIBM.SYSTABAUTH
WHERE
    TTNAME LIKE 'PATIENT%'
    AND TCREATOR = 'FHIRDATA' 
```

# References

Please use these references to address questions beyond those covered in this wiki page: 
- [IBM FHIR Server User's Guide](https://ibm.github.io/FHIR/guides/FHIRServerUsersGuide)
- [IBM FHIR Server Wiki - Schema: Db2 Space Requirements](https://github.com/IBM/FHIR/wiki/Schema:-Db2-Space-Requirements)
- [IBM FHIR Server Wiki - Schema: Db2 SQL Tips](https://github.com/IBM/FHIR/wiki/Schema:-Db2-SQL-Tips)
- [Db2 Design Advisor: db2advis](https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.5.0/com.ibm.db2.luw.admin.cmd.doc/doc/r0002452.html)
- [db2advis command an idiots guide](https://philipcarrington.wordpress.com/2012/06/19/db2advis-command-an-idiots-guide/)
- [Db2 11.5: Structured Query Language (SQL)](https://www.ibm.com/support/producthub/db2/docs/content/SSEPGG_11.5.0/com.ibm.db2.luw.sql.ref.doc/doc/r0001064.html)