# Static-Website-Hosting-on-AWS-S3

📌 Project 4 – Static Website Hosting on AWS S3
📖 Project Overview

This project demonstrates how to host a static website using Amazon S3 without using any server. Amazon S3 provides a simple, scalable, and cost-effective solution for hosting static websites such as HTML, CSS, and JavaScript files.
In this project, a static HTML webpage was deployed using S3 bucket static website hosting feature.

🎯 Objective
Create an S3 bucket
Upload static website files (index.html)
Enable static website hosting
Configure bucket policy for public access
Access website using S3 endpoint URL

🛠️ AWS Services Used
Amazon S3
IAM (for access control)



🏗️ Architecture
User → Browser → S3 Static Website Endpoint → index.html file
No EC2, No Server, No Application Server used.



🔄 Implementation Steps
Step 1: Create S3 Bucket

Go to AWS S3

Click "Create bucket"
Provide unique bucket name
Select region (us-east-1)

Step 2: Disable Block Public Access
Uncheck "Block all public access"
Confirm warning

Step 3: Upload Website File
Upload index.html

Step 4: Enable Static Website Hosting
Go to Properties tab
Enable Static Website Hosting
Set:
Index document → index.html

Step 5: Add Bucket Policy
Allow public read access:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::static-website-demo/*"
    }
  ]
}

Step 6: Access Website
Use S3 website endpoint URL:http://static-website-demo.s3-website-us-east-1.amazonaws.com

🚀 Output

The website displays:
"Static Website Hosted on AWS S3"






