# CloudAuditLogs-DataAccessLogs_Analysis
#01-iam-policy-export.sh
#!/bin/bash

# Export current IAM policy
gcloud projects get-iam-policy $DEVSHELL_PROJECT_ID \
  --format=json > policy.json

# Reapply IAM policy
gcloud projects set-iam-policy $DEVSHELL_PROJECT_ID \
  policy.json

  #02-storage-operations.sh
  #!/bin/bash

# Create bucket
gcloud storage buckets create gs://$DEVSHELL_PROJECT_ID

# Upload file
echo "this is a sample file" > sample.txt
gcloud storage cp sample.txt gs://$DEVSHELL_PROJECT_ID

# Delete bucket recursively
gcloud storage rm -r gs://$DEVSHELL_PROJECT_ID

#03-compute-operations.sh#!/bin/bash

# Create VPC Network
gcloud compute networks create mynetwork --subnet-mode=auto

# Create VM
gcloud compute instances create default-us-vm \
  --machine-type=e2-micro \
  --zone=us-east1-c \
  --network=mynetwork

# Delete VM
gcloud compute instances delete default-us-vm \
  --zone=us-east1-c \
  --delete-disks=all

  #04-audit-log-queries.sh#!/bin/bash

# Read Cloud Storage bucket delete logs
gcloud logging read \
"logName=projects/$DEVSHELL_PROJECT_ID/logs/cloudaudit.googleapis.com%2Factivity \
AND protoPayload.serviceName=storage.googleapis.com \
AND protoPayload.methodName=storage.buckets.delete"

#05-bigquery-audit-query.sql
#standardSQL
SELECT
  timestamp,
  resource.labels.instance_id,
  protopayload_auditlog.authenticationInfo.principalEmail,
  protopayload_auditlog.resourceName,
  protopayload_auditlog.methodName
FROM
  `auditlogs_dataset.cloudaudit_googleapis_com_activity_*`
WHERE
  PARSE_DATE('%Y%m%d', _TABLE_SUFFIX) BETWEEN
  DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY) AND
  CURRENT_DATE()
  AND resource.type = "gce_instance"
  AND operation.first IS TRUE
  AND protopayload_auditlog.methodName = "v1.compute.instances.delete"
ORDER BY
  timestamp,
  resource.labels.instance_id
LIMIT 1000;


  
<img width="1536" height="1024" alt="60acef5b-8491-4665-bb7f-c2e603dc81cf" src="https://github.com/user-attachments/assets/2be43d56-8ab6-44dd-ab3f-f5721984fd3c" />
