## S# bucket storage
## all objets thrown into one big bucket, no actual folders it is seperated by the name (/s3/bucket/it/logs)
## types
## standard (frequently accessed)  Standard-IA Occasionally accessed,  (Glacier/deep archive) rarely accessed

## can have versioning turned on, can grant access to file urls
## can also set versions to do certian things like if older than 30 days move to glacier


## Set up ec2 role to allow to upload log to s3

## S3 pros
## Cheaper, Unlimited capacity, durable, no server dependancy



## EBS
## block storage, this would be like the c drive or any hard drive physically connected to your computrt

## EFS
## file share, like a network share can be connected to multiple instances at the same time


