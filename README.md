# AWS Website Deployment Project

## Project Overview
This project demonstrates the deployment of a static website on Amazon EC2 using Apache Web Server. Amazon S3 is used to store website files, and AWS IAM is used for access management.

## AWS Services Used
- **Amazon EC2:** Hosted the website.
- **Amazon S3:** Stored website files (`index.html` and `style.css`).
- **AWS IAM:** Managed roles and permissions.
- **Security Groups:** Controlled inbound network traffic.

## Technologies Used
- HTML
- CSS
- Amazon Linux 2023
- Apache HTTP Server
- AWS Management Console
- Git and GitHub

## Implementation Steps

### 1. EC2 Instance Creation
- Launched an EC2 instance using Amazon Linux 2023.
- Configured the instance security group.
- Connected to EC2 using SSH and a key pair.

### 2. Apache Web Server Setup
- Updated system packages.
- Installed Apache HTTP Server.
- Started and enabled the Apache service.

### 3. Website Deployment
- Created `index.html` and `style.css`.
- Transferred website files to EC2 using SCP.
- Copied files to `/var/www/html/`.
- Set appropriate file permissions.
- Accessed the website using the EC2 public IPv4 address.

### 4. Amazon S3
- Created an S3 bucket.
- Uploaded `index.html` and `style.css`.
- Kept Block Public Access enabled.

### 5. IAM Configuration
- Reviewed the existing IAM user configuration.
- Created an EC2 IAM Role for the project.
- Followed the principle of least privilege by avoiding unnecessary permissions.

### 6. Security Group Configuration
- SSH (Port 22): Restricted to My IP.
- HTTP (Port 80): Allowed from anywhere to access the public website.

## Testing Results
- EC2 instance status checks passed.
- Apache service was active and running.
- Website was accessible through the public IPv4 address.
- HTML and CSS files were successfully deployed.
- Website files were uploaded to Amazon S3.

## Cost Management
- Monitored AWS resource usage.
- Avoided unnecessary permissions and public S3 access.
- Unused AWS resources should be stopped or deleted to avoid additional charges.

## Project Outcome
Successfully deployed a static website on Amazon EC2 using Apache Web Server and used Amazon S3 for file storage.

## Author
Sakshi Raktate
AWS and DevOps Enthusiast.