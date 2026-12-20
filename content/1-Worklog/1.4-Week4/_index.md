
---
title: "Week 4 Worklog"
date: 2026-11-02
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Week 4: Backend Deployment and AWS Service Integration

**Duration: 02/11/2026 - 05/11/2026**

### 1. Week 4 Objectives

* Understand the methods of deploying and operating Backend applications on AWS.
* Learn how to manage application configurations through Environment Variables.
* Understand how to maintain Node.js Server operations on EC2 and manage application processes.
* Gain an overview of Serverless Computing architecture and understand the differences between Server-based and Serverless models.
* Learn about AWS Lambda, its Function execution mechanism, and its use cases in Backend development.
* Understand Amazon API Gateway and its role in receiving, managing, and routing HTTP requests to Backend services.
* Learn how to integrate API Gateway with Lambda to build APIs without directly managing servers.
* Practice building and testing a simple API using AWS Lambda and API Gateway.

### 2. Tasks to be carried out this week

| Day | Tasks and Activities | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 1 | * Review the process of deploying a Node.js Backend application on Amazon EC2 and understand how Clients send HTTP requests to the Server.<br> * Explore important aspects of Backend application operations, including configuration management, information security, and Server availability.<br> * Study Environment Variables and their role in storing application configuration information.<br> * Learn how to use the dotenv library in Node.js to read and manage environment variables from a `.env` file.<br> * Explore methods of managing sensitive information such as API Keys, Database Credentials, and connection settings.<br> * Learn how to manage Node.js Server processes, restart applications, and maintain Backend availability in a deployment environment.<br> * Explore PM2 and its role in managing and monitoring Node.js processes. | 2026-11-02 | 2026-11-02 | [Node.js Environment Variables](https://nodejs.org/docs/latest/api/environment_variables.html), [PM2 Documentation](https://pm2.keymetrics.io/docs/usage/quick-start/) |
| 2 | * Learn the fundamentals of Serverless Computing and how this model supports application deployment without directly managing servers.<br> * Study AWS Lambda and the basic components of a Lambda Function.<br> * Understand how Lambda Functions operate through Events, Handlers, and Execution Environments.<br> * Explore the Runtime environments supported by AWS Lambda and learn how to use the Node.js Runtime to execute JavaScript code.<br> * Learn about the input components of a Lambda Function, including the Event Object and Context Object.<br> * Study the JSON data structure passed into a Function and how to construct its response.<br> * Explore Lambda execution limits, Timeout settings, and Memory Configuration.<br> * Practice creating a simple Lambda Function using Node.js through the AWS Management Console and testing it with a Test Event. | 2026-11-03 | 2026-11-03 | [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html), [Lambda Node.js](https://docs.aws.amazon.com/lambda/latest/dg/lambda-nodejs.html) |
| 3 | * Learn the fundamentals of Amazon API Gateway and its role in building and managing APIs on AWS.<br> * Study the architecture of API Gateway and how it receives HTTP requests from Clients.<br> * Explore the basic components of API Gateway, including APIs, Resources, Methods, Integrations, and Stages.<br> * Understand the differences between REST API and HTTP API in Amazon API Gateway.<br> * Learn how API Gateway integrates with AWS Lambda to forward requests to Functions for processing.<br> * Study how to configure HTTP methods such as GET and POST, and how to pass data from Clients to Lambda through Request Payloads.<br> * Understand how HTTP Status Codes, Response Headers, and Response Bodies are returned from Lambda to Clients.<br> * Explore how to deploy APIs to a Stage and use the Invoke URL to access them externally. | 2026-11-04 | 2026-11-04 | [Amazon API Gateway Documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html), [API Gateway with Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway.html) |
| 4 | **Practice building and integrating APIs using AWS Lambda and API Gateway:**<br> + Create a Lambda Function using the Node.js Runtime.<br> + Develop a Handler to receive data from the Event Object and process the submitted information.<br> + Practice handling input data and returning results in JSON format.<br> + Create an HTTP API using Amazon API Gateway.<br> + Configure the Integration to connect API Gateway with the Lambda Function.<br> + Set up appropriate HTTP methods to receive requests from Clients.<br> + Deploy the API to a Stage and obtain the Invoke URL for accessibility testing.<br> + Use a web browser or cURL to send HTTP requests and verify API responses.<br> * Study how Lambda and API Gateway work together to receive, process, and return data to Clients.<br> * Make a basic comparison between deploying Backend applications on EC2 and building APIs using the Serverless model.<br> * Evaluate the advantages and application scenarios of each deployment approach in Backend development. | 2026-11-05 | 2026-11-05 | [Build an HTTP API with Lambda](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html), [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |

### 3. Week 4 Achievements

* Gained hands-on experience in configuring Node.js applications through Environment Variables and dotenv, while utilizing PM2 to ensure continuous operation and effective process management.

* Explored the fundamentals of AWS Lambda and the Serverless Computing model, focusing on code execution without the need for manual server administration. The main elements covered included:
  * Handler.
  * Event.
  * Context.

* Successfully created and tested Node.js-based Lambda Functions to gain practical experience with serverless execution.

* Examined how Amazon API Gateway handles incoming HTTP Requests and directs them to AWS Lambda for processing. The study covered several essential aspects of API configuration and deployment:
  * HTTP API.
  * Routes.
  * Methods.
  * API Deployment.

* Completed a practical integration of AWS Lambda and API Gateway, enabling HTTP Requests to be processed by a Lambda Function and returned as JSON responses. API functionality was subsequently validated through cURL.

* Became familiar with two approaches to Backend deployment on AWS, namely EC2 and Serverless, and their respective operational characteristics.

* Recognized the differences in infrastructure responsibilities between EC2-based hosting, which involves direct management of servers and runtime environments, and Lambda-based solutions, where server administration is handled by AWS.
