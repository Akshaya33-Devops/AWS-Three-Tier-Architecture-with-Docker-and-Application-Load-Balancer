\# AWS Three-Tier Architecture with Docker and Application Load Balancer



\## Project Overview



This project demonstrates the deployment of a secure and scalable three-tier architecture on Amazon Web Services (AWS). The application is hosted on a private EC2 instance inside a private subnet using Docker and Nginx. Internet traffic is routed through an Application Load Balancer (ALB), while a Bastion Host provides secure SSH access to the private infrastructure.



\## Architecture



```

Internet

&#x20;   │

&#x20;   ▼

Application Load Balancer (ALB)

&#x20;   │

&#x20;   ▼

Target Group

&#x20;   │

&#x20;   ▼

Private EC2 (App Server)

&#x20;   │

&#x20;   ▼

Docker Container (Nginx)



&#x20;           ▲

&#x20;           │

&#x20;    Bastion Host (Public EC2)

&#x20;           │

&#x20;           ▼

&#x20;         Internet



Private EC2

&#x20;   │

&#x20;   ▼

NAT Gateway

&#x20;   │

&#x20;   ▼

Internet Gateway

```



\## AWS Services Used



\* Amazon VPC

\* Public Subnets

\* Private Subnets

\* Internet Gateway

\* NAT Gateway

\* Route Tables

\* Security Groups

\* EC2 Instances

\* Bastion Host

\* Docker

\* Nginx

\* Target Group

\* Application Load Balancer (ALB)



\## Project Features



\* Custom VPC with secure network design

\* Public and Private Subnets

\* Bastion Host for secure SSH access

\* NAT Gateway for outbound internet connectivity

\* Docker installation on Private EC2

\* Nginx running inside a Docker container

\* Application Load Balancer routing traffic to Private EC2

\* Health checks using Target Groups

\* Production-style AWS networking



\## Deployment Steps



1\. Created a custom VPC.

2\. Created public and private subnets.

3\. Attached an Internet Gateway.

4\. Configured Route Tables.

5\. Created a NAT Gateway.

6\. Launched a Bastion Host in the public subnet.

7\. Launched an App Server in the private subnet.

8\. Connected to the private server through the Bastion Host using SSH.

9\. Installed Docker.

10\. Pulled and deployed the Nginx Docker image.

11\. Created a Target Group.

12\. Registered the App Server with the Target Group.

13\. Created an Internet-facing Application Load Balancer.

14\. Configured the ALB listener to forward traffic to the Target Group.

15\. Verified application accessibility through the ALB DNS.



\## Docker Commands Used



```bash

sudo dnf update -y

sudo dnf install docker -y

sudo systemctl start docker

sudo systemctl enable docker

sudo usermod -aG docker ec2-user



docker run -d -p 80:80 nginx

docker ps

curl http://localhost

```



\## Project Outcome



The application is successfully deployed on a private EC2 instance using Docker. Users access the application through an Application Load Balancer while the application server remains private and secure. The infrastructure follows AWS networking best practices by using a Bastion Host and NAT Gateway.



\## Skills Demonstrated



\* AWS VPC

\* EC2

\* Docker

\* Linux

\* SSH

\* Networking

\* Application Load Balancer

\* Target Groups

\* Security Groups

\* Route Tables

\* NAT Gateway

\* Internet Gateway



\## Future Improvements



\* Deploy a second application server in another Availability Zone.

\* Configure Auto Scaling Group.

\* Integrate Amazon RDS.

\* Store static assets in Amazon S3.

\* Add HTTPS using AWS Certificate Manager.

\* Automate deployment using GitHub Actions or Jenkins.

\* Provision infrastructure using Terraform.



