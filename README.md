This project demonstrates how an Amazon EC2 instance is granted permission to upload objects to an Amazon S3 bucket using an IAM role, without using hard-coded AWS credentials.

🧱 Architecture
Spring Boot Application – Handles file upload logic
Amazon EC2 – Hosts the Spring Boot app
IAM Role (EC2 Role) – Grants permission to upload to S3
Amazon S3 – Stores uploaded files

🔐 IAM Role Configuration
IAM Policy (Example)
Attach the following policy to the EC2 IAM role:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}

🚀 How It Works
Spring Boot uses the AWS SDK
AWS SDK checks the Default Credential Provider Chain
Since the app runs on EC2:
Credentials are automatically fetched from the EC2 IAM role
File is uploaded to S3 securely
✅ No access key
✅ No secret key
✅ No credentials in application.properties

🛡️ Security Benefits
Eliminates credential leakage risk
Follows AWS best practices
Uses least-privilege IAM policies
Fully managed credential rotation by AWS

🧪 Verification
Upload a file via the Spring Boot API
Check the S3 bucket
File should appear without any AWS keys configured.
