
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