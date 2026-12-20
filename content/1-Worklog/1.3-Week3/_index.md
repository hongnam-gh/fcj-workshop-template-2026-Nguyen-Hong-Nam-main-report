
---
title: "Week 3 Worklog"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Week 3: Learning and Deploying EC2 with Node.js Backend

**Duration: 26/10/2026 - 29/10/2026**

### 1. Week 3 Objectives

- Understand Amazon Elastic Compute Cloud (EC2) and its role in providing virtual server resources for deploying and running applications on AWS.
- Explore the fundamental components of EC2, including Instances, AMIs, Instance Types, Key Pairs, and Public IPv4 Addresses.
- Understand the process of launching, configuring, and managing EC2 Instances through the AWS Management Console.
- Learn about the SSH protocol and practice connecting to and managing EC2 Instances remotely.
- Become familiar with the Linux environment and basic commands used for server administration.
- Explore Node.js and Express.js and understand how to build REST APIs using JavaScript.
- Practice deploying a basic Backend application on EC2 and testing its ability to handle HTTP requests.

### 2. Tasks to be carried out this week

| Day | Task Description | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| 1 | - Learn about Amazon Elastic Compute Cloud (EC2) and its role in providing virtual server resources on AWS. <br> - Explore the fundamental components of EC2, including Instances, Amazon Machine Images (AMIs), Instance Types, and Key Pairs. <br> - Study common EC2 Instance Types, their CPU and RAM specifications, and how to select suitable configurations based on application requirements. <br> - Understand the differences between Public IPv4 Addresses and Private IPv4 Addresses when connecting to servers. <br> - Explore EC2 Instance states and how to manage the server lifecycle. <br> - Practice launching an EC2 Instance, selecting Amazon Linux 2023 as the operating system, and configuring basic settings through the AWS Management Console. | 26/10/2026 | 26/10/2026 | [Amazon EC2 Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html), [EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/) |
| 2 | - Learn about the SSH (Secure Shell) protocol and its role in establishing remote connections to servers. <br> - Explore the Key Pair authentication mechanism and the roles of Private Keys and Public Keys during connection establishment. <br> - Understand how to configure access permissions and use Private Key files when connecting to EC2 Instances. <br> - Practice connecting to EC2 Instances through SSH using Terminal on macOS. <br> - Become familiar with basic Linux commands such as `ls`, `cd`, `pwd`, `mkdir`, `touch`, `cat`, `sudo`, and `dnf`. <br> - Learn how to update the operating system and install necessary software on Amazon Linux 2023. <br> - Practice installing Node.js and npm, then verify their versions after completing the environment setup. <br> - Understand how to configure Security Groups to control SSH connections and incoming traffic to the server. | 27/10/2026 | 27/10/2026 | [Connect to Your Linux Instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html), [Amazon Linux 2023 User Guide](https://docs.aws.amazon.com/linux/al2023/ug/) |
| 3 | - Explore Node.js and its role as a JavaScript runtime environment for Backend development. <br> - Learn about Express.js and how the framework is used to build web applications and REST APIs. <br> - Study common HTTP methods, including GET, POST, PUT, and DELETE, and understand how they are used for communication between Clients and Servers. <br> - Explore the basic structure of a Node.js project and how to organize Routes and Controllers directories. <br> - Learn how to initialize a project and manage dependencies using npm and the `package.json` file. <br> - Practice installing Express.js and building a basic REST API. <br> - Understand how Middleware is used to process JSON data from HTTP requests. <br> - Develop basic GET and POST APIs that return responses in JSON format. <br> - Test API functionality using cURL or an HTTP request tool. | 28/10/2026 | 28/10/2026 | [Node.js Documentation](https://nodejs.org/docs/latest/api/), [Express.js Documentation](https://expressjs.com/en/5x/api.html), [MDN HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods) |
| 4 | - **Practice building and deploying a Node.js Backend on EC2:** <br> &emsp; + Prepare the Backend project source code using Node.js and Express.js. <br> &emsp; + Organize the project structure into Routes, Controllers, and Server components. <br> &emsp; + Develop an API to check the application's operational status (Health Check API). <br> &emsp; + Build a GET API to receive URL parameters and a POST API to handle JSON data from Clients. <br> &emsp; + Connect to the EC2 Instance through SSH and prepare the deployment environment. <br> &emsp; + Transfer the source code to the server, install dependencies, and start the Node.js Server. <br> &emsp; + Configure the Security Group to allow access through the appropriate application port. <br> &emsp; + Use the EC2 Public IPv4 Address to access and test the APIs externally. <br> - Send HTTP requests using cURL to verify the Backend's ability to receive and return data. <br> - Examine API responses, evaluate server functionality, and troubleshoot issues encountered during deployment. | 29/10/2026 | 29/10/2026 | [Deploy Node.js Applications](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs.html), [Express.js Getting Started](https://expressjs.com/en/starter/installing.html) |

### 3. Week 3 Achievements

* Developed an understanding of how Amazon EC2 provides virtual servers and supports application deployment within the AWS environment.

* Acquired practical knowledge of launching, configuring, and managing EC2 instances, including establishing secure server connections through SSH.

* Gained familiarity with the Linux environment and essential commands for directory management, software installation, and server operations.

* Acquired foundational knowledge of the technologies used in Backend application development:
  * Node.js.
  * Express.js.
  * npm.

* Applied Routes and Controllers to organize project structures and implemented basic REST APIs using GET and POST methods.

* Gained an understanding of Security Group configurations for managing access to EC2 instances and controlling application ports.

* Completed the deployment of a Node.js Backend application on EC2 and verified API functionality using the Public IPv4 Address and cURL.

* Strengthened technical knowledge and practical skills in EC2, Linux, and Node.js, establishing a foundation for exploring more advanced AWS services in subsequent weeks.