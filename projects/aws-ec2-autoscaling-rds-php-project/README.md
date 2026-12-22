# AWS EC2 Auto Scaling with Amazon RDS – PHP Website Deployment

## Project Overview

This project demonstrates the deployment of a PHP-based website on Amazon EC2, integration with an Amazon RDS MySQL database, and automatic instance management using AWS Auto Scaling.

This project was completed as part of my Advanced Certification in Cloud Computing & DevOps from INTELLIPAAT (iHUB DivyaSampark, IIT Roorkee).

## Architecture and Workflow

1. Amazon EC2 hosts the PHP-based website.
2. An EC2 Launch Template defines the instance configuration.
3. An Auto Scaling Group maintains a minimum of two EC2 instances.
4. Amazon RDS provides the MySQL database.
5. EC2 User Data automates website setup when a new instance launches.
6. The website connects to the RDS MySQL database.

## AWS Services and Technologies

- Amazon EC2
- EC2 Launch Templates
- AWS Auto Scaling
- Amazon RDS
- MySQL
- Apache Web Server
- PHP
- Linux
- EC2 User Data

## Implementation Steps

1. Created an Amazon RDS MySQL database.
2. Created an EC2 Launch Template.
3. Configured an Auto Scaling Group with a minimum of two EC2 instances.
4. Installed Apache, PHP, and MySQL support.
5. Connected the PHP website to the Amazon RDS database.
6. Updated the Launch Template with User Data to automate website configuration.
7. Verified that newly launched EC2 instances automatically displayed the website.
8. Confirmed that both EC2 instances successfully displayed the website.

## Key Learnings

- Understanding EC2 instance configuration and deployment.
- Working with Launch Templates and Auto Scaling Groups.
- Integrating an application with Amazon RDS MySQL.
- Automating instance configuration using EC2 User Data.
- Understanding basic AWS scalability concepts.

## Project Type

AWS  Project | Cloud Computing | Practical Implementation
