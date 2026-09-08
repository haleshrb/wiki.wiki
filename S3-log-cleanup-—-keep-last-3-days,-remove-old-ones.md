
# S3 log cleanup — keep last 3 days, remove old ones

**Goal:** Once every 15 days, run a cleanup that keeps only the last 3 days of `parcel.shoppre.com/YYYY-MM-DD/` folders in the `parcel-server-logs` S3 bucket and removes all older ones.

**How it works:** A Lambda function lists the date-named folders under the prefix, deletes anything older than `RETENTION_DAYS`, and is triggered on a schedule by EventBridge Scheduler every 15 days.

---

## Step 1 — Create the Lambda function
1. AWS Console → search **Lambda** → **Create function**
2. **Author from scratch**
3. Function name: `parcel-log-cleanup`
4. Runtime: **Python 3.12**
5. **Create function**

## Step 2 — Give it S3 permissions
1. **Configuration** tab → **Permissions**
2. Click the execution role link (opens IAM)
3. **Add permissions → Create inline policy** → **JSON** tab → paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:ListBucket", "s3:DeleteObject"],
    "Resource": [
      "arn:aws:s3:::parcel-server-logs",
      "arn:aws:s3:::parcel-server-logs/*"
    ]
  }]
}
~~~


## 4.Next → name it parcel-log-cleanup-policy → Create policy
Step 3 — Add the code

Back on the Lambda function → Code tab → replace lambda_function.py with:
~~~
import os
import boto3
from datetime import datetime, timedelta, timezone

BUCKET = os.environ.get("BUCKET_NAME", "parcel-server-logs")
PREFIX = os.environ.get("PREFIX", "parcel.shoppre.com/")
RETENTION_DAYS = int(os.environ.get("RETENTION_DAYS", "3"))

s3 = boto3.client("s3")


def lambda_handler(event, context):
    # keep the most recent RETENTION_DAYS folders (e.g. 3 -> today, today-1, today-2)
    cutoff = datetime.now(timezone.utc).date() - timedelta(days=RETENTION_DAYS - 1)

    paginator = s3.get_paginator("list_objects_v2")
    result = paginator.paginate(Bucket=BUCKET, Prefix=PREFIX, Delimiter="/")

    deleted_prefixes = []
    for page in result:
        for cp in page.get("CommonPrefixes", []):
            folder = cp["Prefix"]
            date_part = folder.rstrip("/").split("/")[-1]

            try:
                folder_date = datetime.strptime(date_part, "%Y-%m-%d").date()
            except ValueError:
                continue

            if folder_date < cutoff:
                delete_prefix(folder)
                deleted_prefixes.append(folder)

    print(f"Deleted prefixes: {deleted_prefixes}")
    return {"deleted": deleted_prefixes}


def delete_prefix(prefix):
    paginator = s3.get_paginator("list_objects_v2")
    for page in paginator.paginate(Bucket=BUCKET, Prefix=prefix):
        objects = [{"Key": obj["Key"]} for obj in page.get("Contents", [])]
        if objects:
            s3.delete_objects(Bucket=BUCKET, Delete={"Objects": objects})
~~~
## Click Deploy.
# Step 4 — Environment variables
## Configuration → Environment variables → Edit → add:
~~~
Key	               Value
BUCKET_NAME            parcel-server-logs
PREFIX.                parcel.shoppre.com/
RETENTION_DAYS        3
~~~
## Save


# Step 5 — Timeout

Configuration → General configuration → Edit → Timeout = 1 min 0 sec → Save.

# Step 6 — Test it
Test tab → Create new test event → name manual-test, payload {} → Save
Click Test
Confirm output shows {"deleted": [...]} with the expected folders
Check the S3 bucket to confirm nothing unexpected was removed
# Step 7 — Schedule every 15 days
AWS Console → search EventBridge Scheduler → Create schedule
Name: parcel-log-cleanup-15d
Recurring schedule → Rate-based schedule → value 15, unit days (careful — defaults to "hours", must change to "days")
Flexible time window: Off
# Next
Target: AWS Lambda → Invoke → select parcel-log-cleanup
Next → Next (defaults fine) → Create schedule

