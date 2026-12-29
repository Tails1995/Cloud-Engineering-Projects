## RDS - Relationtional databases
## amazon handles the infrastructure, use handles data

## for high avaliablity- Synchronous replication for Multi-AZ DB
## Keeps one up to date and ready for failover


## Read Replica- copy of DB that can handle read queries, this helps cut down traffic on primary database

## Backups, snapshots and point in time recoveries all options for recovering
## point in time is good for exact moments, automated backups follow retenton settings, manual snapshots remain until deleted


## DB storage
## General Purpose SSD (gp3) for everyday workloads
## General Purpose SSD (gp2) older general purpose SSD
## Provisioned IOPS SSD (io1/io2) for constant high I/O performance  
## Magnetic Legacy storage

## instance families
## Burstable(T)- lower cost designed for variable CPU utilization
## General purpose(M) - Balanced for database workloads
## Memory optimizes(R) more memory, caching large amounts of data


## CloudWatch helps monitor database performance and resource utilization.
## Such as read/write IOPS, number of connectons, Resources avaliability

## When you create an RDS database, AWS gives it an endpoint, a DNS hostname that applications use to locate the database.
## The endpoint gives the application a consistent connection address particularly during failovers.


## The four basic database operations (CRUD) Operation	SQL command	Purpose
## Create -	SQL: INSERT	-Add a record
## Read -	SQL: SELECT	-Retrieve records
## Update -	SQL: UPDATE	-Modify records
## Delete -	SQL: DELETE -Delete


