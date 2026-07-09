---
title: "Worklog Week 8"
date: 2026-06-08
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Objectives

* Deploy the backend application using Amazon ECS.
* Manage Docker container images with Amazon ECR.
* Configure an Application Load Balancer for traffic distribution.
* Set up Route 53 and AWS Certificate Manager to provide secure domain access.

### Tasks Completed This Week

| Day | Task | Start Date | Finish Date | Reference |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | ----------- | ----------------------------------------- |
| Monday | - Learn Amazon ECS architecture.<br>&emsp;+ ECS Cluster.<br>&emsp;+ Task Definition.<br>&emsp;+ ECS Service deployment. | 08/06/2026 | 08/06/2026 | https://docs.aws.amazon.com/ecs/ |
| Tuesday | - Create an Amazon ECR repository.<br>&emsp;+ Build Docker images.<br>&emsp;+ Push container images to ECR for deployment. | 09/06/2026 | 09/06/2026 | https://docs.aws.amazon.com/ecr/ |
| Wednesday | - Deploy the backend application on Amazon ECS.<br>&emsp;+ Configure Task Definition and Service.<br>&emsp;+ Verify application availability. | 10/06/2026 | 10/06/2026 | AWS Documentation |
| Thursday | - Configure Application Load Balancer.<br>&emsp;+ Create Target Groups.<br>&emsp;+ Route incoming traffic to ECS tasks. | 11/06/2026 | 11/06/2026 | https://docs.aws.amazon.com/elasticloadbalancing/ |
| Friday | - Configure Route 53 hosted zone.<br>&emsp;+ Request an SSL certificate using AWS Certificate Manager.<br>&emsp;+ Associate the domain with the Load Balancer. | 12/06/2026 | 12/06/2026 | https://docs.aws.amazon.com/route53/ |

### Weekly Achievements

* Successfully containerized the backend application and stored Docker images in Amazon ECR.
* Deployed backend services on Amazon ECS and verified stable operation.
* Configured an Application Load Balancer to distribute traffic efficiently.
* Registered a domain using Route 53 and secured it with an SSL/TLS certificate through AWS Certificate Manager.
* Improved understanding of container-based deployment and cloud networking architecture.

> This week's work provided practical experience with container orchestration and cloud networking, forming the deployment foundation for the e-commerce system.