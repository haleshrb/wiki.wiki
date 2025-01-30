# How to Store Logs in an S3 Bucket (AWS Step-by-Step Guide)

## 🔹 Step 1: Create an S3 Bucket

. Go to AWS S3 Console → [AWS S3](https://s3.console.aws.amazon.com/)
. Click "Create Bucket"
. Enter a Bucket Name: mywebsite-logs
. Choose a Region (Example: us-east-1)
. Disable Block Public Access (Logging doesn't need public access)
. Click "Create bucket"


## Set Up CloudFront Distribution

. Sign in to AWS Console → Go to [AWS CloudFront](https://console.aws.amazon.com/cloudfront/).
. Create a New Distribution
. Click "Create Distribution"
. Origin: Enter your website’s S3 bucket, EC2 instance, or custom domain (e.g., example.com).
. Protocol: Choose HTTP/HTTPS as per your setup.
. Cache Policy: Use AWS defaults or configure a custom one.
. Click "Create"


#  Install & Configure AWS CLI on Server
~~~
sudo yum install aws-cli -y
aws configure

~~~

## Enter:

. AWS Access Key ID: YOUR_ACCESS_KEY
. AWS Secret Access Key: YOUR_SECRET_KEY
. Default region: Same as S3 bucket
. Default output format: json

### Verify
~~~
aws s3 ls
~~~

#  Using Logrotate (Recommended)

## Modify the logrotate configuration:
~~~
sudo nano /etc/logrotate.d/nginx
~~~
# Add:
~~~
/var/log/nginx/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    sharedscripts
    postrotate
        /bin/systemctl reload nginx > /dev/null 2>/dev/null || true
        /usr/bin/aws s3 cp /var/log/nginx/access.log s3://nginx-logs-bucket/nginx-access-$(date +\%Y-\%m-\%d).log
        /usr/bin/aws s3 cp /var/log/nginx/error.log s3://nginx-logs-bucket/nginx-error-$(date +\%Y-\%m-\%d).log
    endscript
}
~~~
### Save and test:

## Verify Logs in S3
~~~
aws s3 ls s3://nginx-logs-bucket/
~~~

# Check Your AWS CLI Configuration
~~~
aws configure list
~~~







