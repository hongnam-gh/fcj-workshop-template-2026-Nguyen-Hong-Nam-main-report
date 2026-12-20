
---
title: "Week 5 Worklog"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Week 5: Database Integration and Backend Development on AWS

**Duration: 09/11/2026 - 13/11/2026**

### 1. Week 5 Objectives

* Understand the fundamentals of Amazon DynamoDB and its role in storing and managing data on AWS.
* Learn the basic concepts of NoSQL Databases and the differences between Relational Databases and NoSQL Databases.
* Understand the data structures in DynamoDB, including Tables, Items, Attributes, and Primary Keys.
* Study how to design DynamoDB Tables using Partition Keys and Sort Keys.
* Learn how to perform data operations such as reading, writing, updating, and deleting data in DynamoDB.
* Explore how to integrate AWS Lambda with Amazon DynamoDB using the AWS SDK for JavaScript.
* Learn how to use data operation commands such as PutItem, GetItem, UpdateItem, DeleteItem, and Scan.
* Practice building CRUD APIs to manage data through Lambda and API Gateway.
* Learn about Amazon CloudWatch and how to use Logs to monitor, troubleshoot, and debug Lambda Functions.

### 2. Tasks to be carried out this week

| Day | Tasks and Activities | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 1 | * Learn the fundamentals of Amazon DynamoDB and its role in the AWS ecosystem.<br> * Study the concept of NoSQL Databases and the characteristics of non-relational databases.<br> * Understand the differences between Relational Databases and NoSQL Databases in terms of data structures, storage, and querying methods.<br> * Explore the basic components of DynamoDB, including Tables, Items, and Attributes.<br> * Learn about Primary Keys and the two types of primary keys: Partition Keys and Composite Primary Keys.<br> * Study how DynamoDB uses Partition Keys to distribute and retrieve data.<br> * Explore the data types supported by DynamoDB, such as String, Number, Binary, Boolean, List, and Map.<br> * Learn about common use cases of DynamoDB in Backend applications. | 2026-11-09 | 2026-11-09 | [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html), [Core Components of Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| 2 | * Learn how to create and manage DynamoDB Tables through the AWS Management Console.<br> * Study how to choose appropriate Partition Keys and Sort Keys based on application data structures.<br> * Practice creating a DynamoDB Table to store expense records.<br> * Learn how to add new Items and manage Attributes within a Table.<br> * Explore data retrieval operations using GetItem, Query, and Scan.<br> * Study how to insert, update, and delete data using DynamoDB operations.<br> * Explore Read Capacity, Write Capacity, and the Capacity Modes supported by DynamoDB.<br> * Practice inspecting data and performing basic operations directly through the AWS Management Console. | 2026-11-10 | 2026-11-10 | [Working with Tables and Data in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithTables.html), [DynamoDB Data Operations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html) |
| 3 | * Learn about the AWS SDK for JavaScript and its role in connecting to and interacting with AWS services using Node.js.<br> * Study how to install and configure the AWS SDK in a Node.js environment.<br> * Understand the differences between AWS SDK for JavaScript v2 and v3.<br> * Become familiar with the required packages, including `@aws-sdk/client-dynamodb` and `@aws-sdk/lib-dynamodb`.<br> * Learn how to use DynamoDBClient and DynamoDBDocumentClient to send requests to DynamoDB.<br> * Explore data operation commands such as PutCommand, GetCommand, UpdateCommand, DeleteCommand, and ScanCommand.<br> * Study how to configure IAM permissions through a Lambda Execution Role to allow access to DynamoDB.<br> * Practice integrating Lambda with DynamoDB and testing data retrieval and storage through a Function. | 2026-11-11 | 2026-11-11 | [AWS SDK for JavaScript](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/welcome.html), [DynamoDB Document Client](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/programming-with-javascript.html) |
| 4 | * Learn how to build Backend APIs following the CRUD model using AWS Lambda, API Gateway, and DynamoDB.<br> * Study how to organize Lambda Functions to handle different application features.<br> * Practice building a POST API to create expense records and store data in DynamoDB.<br> * Build a GET API to retrieve expense records and access individual records by ID.<br> * Build a PUT API to update existing expense records.<br> * Build a DELETE API to remove records from DynamoDB.<br> * Configure Routes and HTTP Methods in API Gateway to connect with the corresponding Lambda Functions.<br> * Practice testing APIs using Postman and verifying stored data in DynamoDB. | 2026-11-12 | 2026-11-12 | [DynamoDB CRUD Operations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html), [API Gateway with Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway.html) |
| 5 | * Learn the fundamentals of Amazon CloudWatch and its role in monitoring AWS resources.<br> * Study CloudWatch Logs and how they store execution logs from Lambda Functions.<br> * Learn how to use `console.log()` and `console.error()` to record information during Function execution.<br> * Practice inspecting Log Groups and Log Streams to monitor recorded application activities.<br> * Explore how to identify and troubleshoot common errors when Lambda connects to DynamoDB.<br> * Investigate issues related to IAM Permissions, input data, and API Gateway configurations.<br> * Consolidate knowledge of DynamoDB, Lambda, and API Gateway through the development of CRUD Backend APIs.<br> * Evaluate how AWS services work together to build a Serverless Backend application. | 2026-11-13 | 2026-11-13 | [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [AWS Lambda Logging](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |

### 3. Week 5 Achievements

* The study of Amazon DynamoDB focused on NoSQL database concepts, their differences from relational databases, and several fundamental components:
  * Tables.
  * Items.
  * Attributes.
  * Partition Keys.
  * Sort Keys.

* Creating DynamoDB Tables and performing basic data management operations helped reinforce the concepts covered during the learning process.

* Developed a CRUD-based Backend API for expense tracking, combining AWS Lambda, Amazon API Gateway, and Amazon DynamoDB to handle requests and manage application data.

* Working with the AWS SDK involved inserting, retrieving, updating, and deleting records. IAM Execution Roles were configured to allow Lambda Functions to access DynamoDB with the required permissions.

* Understood that AWS Lambda was connected to DynamoDB using the AWS SDK for JavaScript, with DynamoDBClient and DynamoDBDocumentClient used to establish connections and perform database operations.

* API functionality was tested through Postman, covering four HTTP methods:
  * GET.
  * POST.
  * PUT.
  * DELETE.

* Monitoring and troubleshooting tasks were carried out using Amazon CloudWatch, particularly by reviewing Logs to observe Lambda Function executions and investigate errors during Backend integration.

* The interaction between API Gateway, Lambda, and DynamoDB demonstrated how a Serverless Backend handles HTTP Requests, executes application logic, and stores or retrieves data.

* These practical activities provided a clearer understanding of the Backend API development workflow on AWS, covering request processing, business logic implementation, and database management.
