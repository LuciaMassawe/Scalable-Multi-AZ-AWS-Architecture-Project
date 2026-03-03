# Scalable-Multi-AZ-AWS-Architecture-Project
This project demonstrates a highly available, fault-tolerant AWS architecture optimized for scalability, resilience, performance, and cost efficiency.


**Architecture Overview**
- User traffic flows through Route 53 and CloudFront to an Application Load Balancer (ALB) in public subnets.
- The ALB distributes requests to EC2 Auto Scaling instances in private subnets across multiple Availability Zones.
- Amazon RDS Multi-AZ ensures database high availability.
- Amazon S3 provides durable storage with lifecycle-based cost optimization.
- CloudWatch monitors metrics and alarms.
- IAM policies control secure access.


**Key Components & Impact**
-	VPC: Configured with public and private subnets across 2 Availability Zones, providing high availability, network isolation, and fault tolerance.
-	EC2 Launch Template: Defines the AMI, instance type, security groups, and configuration, ensuring standardized compute provisioning and horizontal scalability.
-	Auto Scaling Group: Distributes EC2 instances across private subnets, automatically handling traffic spikes and optimizing infrastructure costs.
-	RDS Multi-AZ: MySQL database deployed with automatic failover, providing high resilience and minimizing downtime.
-	S3: Stores static content, backups, and logs, with lifecycle policies for cost-efficient, durable storage.
-	CloudWatch: Monitors system performance, metrics, and alerts, ensuring operational visibility.
  
[Scalable Multi-AZ AWS Architecture Project.pdf](https://github.com/user-attachments/files/25723399/Scalable.Multi-AZ.AWS.Architecture.Project.pdf)


