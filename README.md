# aws-three-tier-cicd-pipeline

📌 Project Overview

This project demonstrates the design and implementation of a highly available, scalable, and secure three-tier web application architecture on Amazon Web Services (AWS).

The architecture uses multiple Availability Zones to provide high availability and fault tolerance. It separates the application into three independent layers: Presentation Tier, Application Tier, and Database Tier.

AWS services such as CloudFront, Route 53, Application Load Balancer, EC2, RDS MySQL, ACM, and CloudWatch are used to build a reliable cloud infrastructure.


🏗️ Architecture Diagram

<img width="800" height="417" alt="proj" src="https://github.com/user-attachments/assets/8d0fac00-ca4c-419c-a2c6-c1d0ebef6331" />




🎯 Project Objectives

-Design a highly available AWS infrastructure.
-Implement a three-tier application architecture.
-Distribute incoming traffic using Application Load Balancers.
-Improve application performance using Amazon CloudFront.
-Deploy frontend and backend applications on EC2 instances.
-Configure a highly available MySQL database using Amazon RDS.
-Monitor application health and infrastructure using CloudWatch.
-Implement scalability and fault tolerance across multiple Availability Zones.



🔄 Application Traffic Flow Steps

1. Create own VPC.
2. Create Security Group.
3. Create S3 Bucket for code.
4. Create IAM Role.
5. Create RDS MYSQL.
6. Create App server and setup application.
7. Create internal Load Balancer for app serves.
8. Create Web server and setup Nginx.
9. Create External Load Balancer for web servers.
10. Create AutoScaling-Group for web servers.
11. Create AutoScaling-Group for App servers.
    - Parameter store for storing secrets(username,password).
    - Create S3 bucket for Artifacts.
    - configuring CodeDeploy for Application Tier.
    - configuring AWS CodeBuild for Web/Presentation Tier.
    - configuring CodeDeploy for Web/Presentation Tier.
    - configuring AWS CodePipeline for Web/Presentation Tier.
12. Setup HTTPS
13. Setup Route53  




👨‍💻 Conclusion

This project demonstrates a scalable, secure, and highly available three-tier architecture using AWS cloud services.

It provides practical exposure to cloud infrastructure, networking, application deployment, database management, load balancing, security, and monitoring.

The architecture can serve as a foundation for deploying production-oriented web applications on AWS.      
