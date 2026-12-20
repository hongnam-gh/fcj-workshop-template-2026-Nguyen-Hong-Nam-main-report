
---
title: "Week 12 Worklog"
date: 2026-12-28
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

# Week 12: Web Game System Deployment and Testing on AWS

**Duration: 26/12/2026 - 30/12/2026**

### 1. Week 12 Objectives

* Study the process of deploying and operating a Full Stack Web Game application on AWS.
* Learn about Docker and methods for packaging a Node.js Backend application into a Container.
* Study Amazon ECS and AWS Fargate for managing, deploying, and operating Container applications.
* Learn how to configure the Backend deployment environment and manage the components required to maintain Server operations.
* Study how to use Amazon S3 and CloudFront to store and distribute Frontend content.
* Learn how to establish connections between Frontend and Backend in an actual deployment environment.
* Study methods for managing Environment Variables, security configurations, and access permissions for AWS services.
* Practice testing the integration of Gameplay, Socket.IO, and Amazon DynamoDB within the Multiplayer system.
* Learn about Amazon CloudWatch and how to monitor application operations, record Logs, and detect errors.
* Study methods for evaluating performance, AWS resource costs, and summarizing system deployment results.

### 2. Tasks to be carried out this week

| Day | Tasks and Activities | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 1 | * Learn about the overall process of deploying Full Stack applications on AWS.<br> * Study Frontend and Backend deployment architecture in a Cloud Computing environment.<br> * Learn about Docker and the role of Containerization in application deployment.<br> * Study basic Docker components such as Images, Containers, and Dockerfile.<br> * Learn methods for packaging the Node.js Backend into a Docker Image.<br> * Practice creating a Dockerfile and testing application execution inside a Container.<br> * Study how to manage Dependencies, environment configurations, and application connection ports.<br> * Evaluate the use of Docker in preparation for deploying the Backend on AWS. | 28/12/2026 | 28/12/2026 | [Docker Documentation](https://docs.docker.com/), [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/), [Node.js Documentation](https://nodejs.org/en/docs) |
| 2 | * Study Amazon Elastic Container Service (ECS) and AWS Fargate.<br> * Learn the differences between operating applications on EC2 and deploying Containers using AWS Fargate.<br> * Study Amazon ECS components such as Clusters, Task Definitions, Tasks, and Services.<br> * Learn how to configure CPU, Memory, and Networking resources for Container applications.<br> * Study the process of using Amazon Elastic Container Registry (ECR) to store Docker Images.<br> * Learn how to configure ECS Task Definitions and deploy the Node.js Backend on AWS Fargate.<br> * Study methods for managing Environment Variables, Security Groups, and IAM access permissions.<br> * Check network connectivity requirements and the ability to maintain Backend operations in the deployment environment. | 29/12/2026 | 29/12/2026 | [Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html), [AWS Fargate Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html), [Amazon ECR Documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| 3 | * Learn methods for deploying the Web Game Frontend through Amazon S3 and CloudFront.<br> * Study how to prepare and organize HTML, CSS, JavaScript, and Game Asset files for deployment.<br> * Learn the process of uploading Frontend content to Amazon S3 for storage.<br> * Study how to use CloudFront Distributions to deliver content to users.<br> * Learn how to configure Origin Access Control (OAC) to restrict direct access to S3.<br> * Study methods for configuring the connection address between Frontend and Node.js Backend after deployment.<br> * Learn about HTTPS, CORS, and Socket.IO connection requirements in a Web environment.<br> * Test Frontend content loading and identify potential issues when integrating with Backend. | 30/12/2026 | 30/12/2026 | [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), [Socket.IO Documentation](https://socket.io/docs/v4/) |
| 4 | * Study the process of testing the Web Game system after integrating Frontend and Backend components.<br> * Learn how to test Gameplay developed using Phaser 4 and Matter.js.<br> * Practice testing the establishment and maintenance of connections between Client and Node.js Server through Socket.IO.<br> * Study methods for testing Multiplayer events and Game State synchronization.<br> * Learn how to verify data retrieval and update operations on Amazon DynamoDB.<br> * Test the handling of disconnections, error responses, and invalid data.<br> * Study how to monitor requests, events, and processing results across system components.<br> * Evaluate the coordination between Frontend, Backend, and database components in a testing environment. | 31/12/2026 | 31/12/2026 | [Phaser Documentation](https://docs.phaser.io/), [Matter.js Documentation](https://brm.io/matter-js/docs/), [Socket.IO Documentation](https://socket.io/docs/v4/), [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 5 | * Learn about Amazon CloudWatch and its role in monitoring applications on AWS.<br> * Study components such as CloudWatch Metrics, Logs, and Alarms.<br> * Learn how to monitor Logs and the operational status of the Backend deployed on Amazon ECS.<br> * Study methods for detecting and analyzing errors during application operation.<br> * Learn how to use AWS Billing and Cost Explorer to monitor resource costs.<br> * Study factors affecting the operating costs of ECS, Fargate, S3, and CloudFront.<br> * Evaluate the deployment architecture and identify areas for improvement in performance, security, and scalability.<br> * Summarize research and testing results and outline directions for further system development. | 01/01/2027 | 01/01/2027 | [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html), [Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) |

### 3. Week 12 Achievements

* The process of deploying a Full Stack application on AWS was explored through studying system architecture, packaging the Node.js Backend with Docker, and preparing the Container operating environment.

* Backend deployment solutions were examined based on the following services and technical components:
  * Docker.
  * Amazon ECR.
  * Amazon ECS.
  * AWS Fargate.

* Frontend distribution methods were studied through Amazon S3 and CloudFront, including access configuration, security, and Backend connectivity.

* System testing focused on the integration of Gameplay, real-time communication, and data storage to evaluate how the components operate within the Multiplayer application.

* The technologies used during integration testing included:
  * Phaser 4 and Matter.js.
  * Node.js and Socket.IO.
  * Amazon DynamoDB.
  * Amazon S3 and CloudFront.

* System monitoring was explored through Amazon CloudWatch, supporting the tracking of Logs and Metrics and the identification of issues during application operation.

* Evaluating AWS resources helped identify factors affecting costs, performance, and security, while suggesting adjustments appropriate to the project's scale.

* The week's research and testing activities contributed to refining the deployment approach for the Web Game system on AWS, providing a foundation for further application optimization and expansion.
