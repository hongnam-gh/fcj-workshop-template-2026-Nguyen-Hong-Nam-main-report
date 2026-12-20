
---
title: "Week 11 Worklog"
date: 2026-12-21
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Week 11: Amazon DynamoDB Integration and Data Management Development for a Multiplayer Web Game

**Duration: 21/12/2026 - 25/12/2026**

### 1. Week 11 Objectives

* Study methods for integrating a database into the Backend of a Multiplayer Web Game application.
* Learn about the role of Amazon DynamoDB in storing and managing application data on the AWS platform.
* Reinforce knowledge of the NoSQL model and how to organize data for Multiplayer operations.
* Study data structure design methods based on the system's data retrieval and update requirements.
* Learn how to use AWS SDK for JavaScript to connect the Node.js Backend with Amazon DynamoDB.
* Practice developing data retrieval, creation, update, and deletion operations through Backend Logic.
* Study how to manage data related to players, game sessions, and activity results within the application.
* Learn methods for coordinating Socket.IO and DynamoDB to handle data changes in a Multiplayer environment.
* Study how to distinguish persistent data from Game State that is continuously updated in Server memory.
* Improve skills in testing, error handling, and Source Code organization when integrating a database into the Backend system.

### 2. Tasks to be carried out this week

| Day | Tasks and Activities | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 1 | * Learn about the role of databases in Multiplayer Web Game architecture.<br> * Review the operating principles of Amazon DynamoDB and the NoSQL storage model.<br> * Study how to identify the types of data that need to be managed within the application.<br> * Learn data design methods based on Backend data retrieval requirements.<br> * Study the structure of Tables, Items, Attributes, and Primary Keys in DynamoDB.<br> * Learn the difference between persistent data and game states managed in memory.<br> * Analyze approaches for integrating DynamoDB into the project's current Backend structure. | 21/12/2026 | 21/12/2026 | [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html), [DynamoDB Core Components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html), [DynamoDB Data Modeling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling.html) |
| 2 | * Study how to use AWS SDK for JavaScript in a Node.js application.<br> * Learn the process of configuring connections between the Backend and Amazon DynamoDB.<br> * Study methods for managing AWS Credentials and service access configurations.<br> * Learn how to use DynamoDB Document Client to perform data operations.<br> * Practice organizing database connection and data retrieval components within the Backend.<br> * Study basic operations such as Put, Get, Update, and Delete.<br> * Test database connectivity, data retrieval, and response handling from DynamoDB. | 22/12/2026 | 22/12/2026 | [AWS SDK for JavaScript v3](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/welcome.html), [DynamoDB JavaScript Examples](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/javascript_dynamodb_code_examples.html), [AWS Credentials](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/setting-credentials-node.html) |
| 3 | * Learn how to organize data retrieval and management operations in the Node.js Backend.<br> * Study methods for separating Database Logic and Business Logic into independent components.<br> * Practice developing data storage and update operations for the Multiplayer application.<br> * Learn how to manage information related to players and game sessions.<br> * Study methods for processing input data before performing DynamoDB operations.<br> * Learn how to use Condition Expressions to prevent invalid update operations.<br> * Test data retrieval results and handle cases where the required information cannot be found. | 23/12/2026 | 23/12/2026 | [DynamoDB Read and Write Operations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html), [DynamoDB Condition Expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html), [Node.js Documentation](https://nodejs.org/en/docs) |
| 4 | * Study how to coordinate Multiplayer operations with the data storage system.<br> * Learn about the relationship between Socket.IO Events, Backend Logic, and DynamoDB operations.<br> * Practice handling data changes that occur during Client-Server interactions.<br> * Study methods for maintaining Game State in Server memory while storing necessary information in the database.<br> * Learn how to organize processing flows to avoid unnecessary database queries.<br> * Study methods for sending responses to Clients after the Backend completes data operations.<br> * Test the coordination between the real-time communication system and data management functions. | 24/12/2026 | 24/12/2026 | [Socket.IO Documentation](https://socket.io/docs/v4/), [Socket.IO Emitting Events](https://socket.io/docs/v4/emitting-events/), [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 5 | * Continue testing database connections and data operations between the Node.js Backend and DynamoDB.<br> * Study how to handle errors during data retrieval, updates, and storage.<br> * Learn methods for improving query efficiency and reducing unnecessary operations.<br> * Test how the system processes data when multiple requests are sent from Clients.<br> * Review DynamoDB access permissions and authorization principles using IAM.<br> * Use testing and logging tools to monitor Backend operations.<br> * Adjust the Source Code structure to improve maintainability and support new feature integration.<br> * Summarize practical results and evaluate Backend readiness for subsequent deployment stages. | 25/12/2026 | 25/12/2026 | [DynamoDB Best Practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html), [IAM for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/security-iam.html), [Node.js Debugging](https://nodejs.org/en/learn/getting-started/debugging) |

### 3. Week 11 Achievements

* Integrating Amazon DynamoDB into the Web Game helped determine suitable methods for storing and managing Backend data, while distinguishing persistent data from continuously updated Game State.

* Knowledge of NoSQL database design was applied to organizing information, selecting keys, and developing data retrieval methods based on application requirements.

* Database integration activities focused on the following technologies and technical components:
  * Amazon DynamoDB.
  * AWS SDK for JavaScript.
  * DynamoDB Document Client.
  * Node.js Backend.

* Practicing data storage, retrieval, and update operations improved Backend processing capabilities, input validation, and error management.

* The coordination between Socket.IO and DynamoDB was studied to connect Multiplayer events with data management while reducing unnecessary database queries.

* During development, attention was given to several data management mechanisms:
  * CRUD Operations.
  * Primary Keys.
  * Condition Expressions.
  * Data Validation.

* System testing helped evaluate the ability to handle multiple requests, monitor data retrieval operations, and review access permissions through IAM.

* The Backend foundation established through database integration supports further development of Multiplayer operations and preparation for deploying and operating the application on AWS.
