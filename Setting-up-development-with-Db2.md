
# How-to

in addition to db2 docker(like install and use db2 in vm or local machine) or about using docker




# Gotchas

## DB2 Multitenant: Using TENANT_ID in a Query

## DB2 Container using Bash

## DB2 Container needs a Restart: SQLCODE=-289, SQLSTATE=57011
If you hit a memory constrained situation, you see the above SQL Code and State - check your memory on your system, and boost your docker resources if needed (and restart docker). 

## DB2 Container needs a Restart: SQLCODE=-930, SQLSTATE=57011
If you see "[SQL0930N There is not enough storage available to process the statement.](https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.5.0/com.ibm.db2.luw.messages.sql.doc/com.ibm.db2.luw.messages.sql.doc-gentopic4.html#sql0930n)", it's an indication that you need to restart the container. 

db2 "SELECT DISTINCT TABSCHEMA FROM SYSCAT.TABLES;"

Most likely you have built or created a db2 instance without the right memory allocation or trial license. 

```
# Set the instance_memory and enable to 90 days trail license to avoid memory allocation failures.
#/opt/ibm/db2/V11.5/adm/db2licm -r db2dec && /opt/ibm/db2/V11.5/adm/db2licm -a /var/db2/db2trial.lic
echo “Adding the 90-day trial license...”
/opt/ibm/db2/V11.5/adm/db2licm -a /var/db2/db2trial.lic
```

# Reorg and Run Stats
If you need to reorg and runstats on the local db2, you should refer to the [guide](http://www.dbatodba.com/db2/how-to-do/how-to-run-reorg-reorgchk-and-runstat-on-all-tables-in-a-database) which provides some handy scripts for executing across all tables. 



