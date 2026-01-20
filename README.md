# AWS-CI-CD-Pipeline
AWS CI/CD Pipeline for Java Application using Elastic Beanstalk

## 📌 Project Overview
This project demonstrates an **end-to-end CI/CD pipeline on AWS** for a **Java-based application** using managed AWS services.  
The pipeline automates **source integration, build, artifact storage, and deployment** to a highly available Elastic Beanstalk environment backed by an RDS database.

> ⚠️ AWS resources are not kept running to avoid costs.  
> This repository documents the **architecture, configuration, and workflow** used in a real AWS setup.

---

## 🧰 Services Used
- **AWS Elastic Beanstalk** – Application hosting & auto-scaling
- **Amazon RDS (MySQL)** – Relational database
- **AWS CodePipeline** – CI/CD orchestration
- **AWS CodeBuild** – Build & artifact generation
- **Amazon S3** – Build artifact storage
- **GitHub** – Source code repository
- **IAM** – Roles & permissions

---

## 🏗️ Architecture Overview

GitHub
↓
AWS CodePipeline
↓
AWS CodeBuild
↓
Amazon S3 (Artifacts)
↓
Elastic Beanstalk (Load Balanced)
↓
Amazon RDS (MySQL)


---

## 🚀 Elastic Beanstalk Configuration

### Application Setup
- Application type: **Java (Tomcat)**
- Platform: **Apache Tomcat on Amazon Linux**
- Environment type: **Load Balanced**
- Instances: **Auto Scaling Group (Min: 2)**
- Load Balancer: **Application Load Balancer**
- Session stickiness: **Enabled**
- Deployment strategy: **Rolling updates (50%)**

### Infrastructure Details
- VPC: Default
- Public IP: Enabled
- Availability Zones: All available
- Root volume: **GP3 (SSD)**
- Tags: Project:"Name"


### Security
- Elastic Beanstalk creates its own security group
- Key pair created for EC2 instance access

---

## 🗄️ Database (Amazon RDS)

### Configuration
- Engine: **MySQL**
- Template: **Free Tier**
- Storage: **GP2**
- DB Name: `accounts`
- Credentials: Username & password configured
- VPC Security Group: Custom

### Security Group Rules
- Inbound rule added: Allow RDS Instance Security Group from port 3306 in RDS Security Group



### Database Setup
- Logged into one of the EC2 instances
- Installed MariaDB client:
```bash
dnf install mariadb -y

Downloaded DB setup script using wget
Initialized database schema for the application

### AWS CodeBuild Configuration
- Project Settings:
- Pricing model: Pay-as-you-go
- Source provider: GitHub
- Provisioning model: On-demand
- Environment:
- OS: Ubuntu
- Image: Managed image
- Compute: EC2
- Service role: Newly created (minimum required permissions)

### Build Configuration
- Build commands defined in: buildspec.yml
- Artifacts{type:Amazon S3, Packaging:None}
- Logs: (CloudWatch Enabled)


### AWS CodePipeline Configuration
- Pipeline Type
- Custom pipeline
- Stages
- Source – GitHub
- Build – AWS CodeBuild
- Deploy – Elastic Beanstalk
- IAM Configuration
- Pipeline IAM role updated to allow:
- Elastic Beanstalk access
- S3 artifact access

✅ Deployment Verification
- After successful pipeline execution:
- Application accessed using Elastic Beanstalk Load Balancer URL
- Application successfully connected to RDS database



📌 Key DevOps Concepts Demonstrated
- CI/CD using AWS managed services
- Infrastructure configuration via AWS Console
- Load-balanced and auto-scaled application deployment
- Secure database connectivity using security groups
- Artifact-based deployments
- IAM role-based access control

📝 Notes

- This project is documented for learning and portfolio purposes
- AWS resources are terminated after testing to avoid charges
- Screenshots and configuration details can be shared upon request

👤 Author

Kunal
DevOps | Cloud | CI/CD