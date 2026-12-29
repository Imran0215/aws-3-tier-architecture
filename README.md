# AWS 3-Tier Architecture Deployment

A highly available, scalable, and secure **3-Tier Web Architecture** deployed on AWS (`us-east-1`). This project separates the **Presentation (Web)**, **Application**, and **Database** layers across multiple Availability Zones to ensure fault tolerance and ease of maintenance.

## 🏗️ Architecture Diagram

![AWS 3-Tier Architecture](images/architecture-diagram.png)

## 📐 Architecture Overview

1. **Presentation Layer (Web Tier):** Hosted on EC2 instances (`t3.micro`) running **Nginx** in public subnets, fronted by an internet-facing **Application Load Balancer (`three-tier-alb`)**.
2. **Application Layer (App Tier):** Isolated EC2 instances (`private-2-1`, `private-2-2`) residing in private subnets, managed by an **Auto Scaling Group (`private-app-asg`)** using a custom **Launch Template** and **AMI (`private-app-ami`)**.
3. **Database Layer (Data Tier):** **Amazon RDS (MySQL/MariaDB)** deployed in dedicated private subnets via a DB Subnet Group (`default-vpc-...`), accessible only from the private application tier.

## 🛠️ AWS Services Used

* **Networking:** Amazon VPC (`10.0.0.0/16`), 6 Subnets (2 Public, 4 Private), Internet Gateway (`3-tier-igw`), NAT Gateway, Public & Private Route Tables
* **Compute:** Amazon EC2 (`t3.micro`), Custom AMIs, Launch Templates
* **Load Balancing & Scaling:** Application Load Balancer (ALB), Target Groups (`three-tier-web-tg`), Auto Scaling Groups (ASG)
* **Database:** Amazon RDS (MySQL)
* **Management & Verification:** AWS Systems Manager (Session Manager), Nginx

## 🚀 Implementation Steps

1. **VPC & Networking Setup:** Created a custom VPC (`10.0.0.0/16`) with 2 public subnets (`10.0.1.0/24`, `10.0.2.0/24`) and 4 private subnets (`10.0.11.0/24`, `10.0.12.0/24`, `10.0.21.0/24`, `10.0.22.0/24`). Configured an Internet Gateway for public access and a NAT Gateway for outbound private subnet traffic.
2. **EC2 & Web Tier Setup:** Launched EC2 instances across public and private subnets and configured Nginx on the web tier.
3. **Load Balancer Configuration:** Created a Target Group (`three-tier-web-tg`) on HTTP port 80 and attached it to an internet-facing Application Load Balancer (`three-tier-alb`) spanning 2 Availability Zones.
4. **AMI & Auto Scaling:** Created a custom AMI (`private-app-ami`) from the configured instance, set up a Launch Template, and deployed an Auto Scaling Group (`private-app-asg`) with a desired capacity of 2 healthy instances.
5. **RDS Database Setup:** Created a DB Subnet Group across private subnets and launched the RDS MySQL database (`appdb`).
6. **Connectivity & Verification:**
   * Verified the web tier directly via EC2 public IPs and through the ALB DNS endpoint.
   * Connected securely to the private EC2 instances via AWS Systems Manager Session Manager.
   * Connected to the RDS database from the private tier, created the `project_test` table, inserted test records, and verified data retrieval.

## 📄 Full Documentation

For step-by-step screenshots and console outputs, view the complete project documentation here: [AWS-3-Tier-Architecture-Documentation.pdf](AWS-3-Tier-Architecture-Documentation.pdf).

## 👤 Author
Mohammad Imran
AWS Devops & cloud Engineering Enthusiast
**Mohammad Imran**  
AWS DevOps & Cloud Engineering Enthusiast
