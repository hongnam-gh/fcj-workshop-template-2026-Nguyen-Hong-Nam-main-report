
---
title: "Week 6 Worklog"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Week 6: Exploring and Deploying Storage and Content Delivery on AWS

**Duration: 16/11/2026 - 20/11/2026**

### 1. Week 6 Objectives

* Understand the fundamentals of Amazon S3 and its role in storing and managing data on AWS.
* Learn the concept of Object Storage and how it differs from File Storage and Block Storage.
* Explore the main components of Amazon S3, including Buckets, Objects, Object Keys, and Storage Classes.
* Study how to create, configure, and manage S3 Buckets through the AWS Management Console.
* Learn how to upload, download, organize, and delete data stored in Amazon S3.
* Explore data security mechanisms in S3 using IAM Policies, Bucket Policies, and Block Public Access.
* Understand the fundamentals of Content Delivery Networks (CDNs) and their role in distributing content over the Internet.
* Study Amazon CloudFront and how Edge Locations, Origins, Distributions, and Caching work.
* Learn how to integrate Amazon S3 with CloudFront to distribute static content.
* Practice configuring Origin Access Control (OAC), testing content accessibility, and managing CloudFront Cache.

### 2. Tasks to be carried out this week

| Day | Tasks and Activities | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 1 | * Learn the fundamentals of Amazon S3 and its common use cases within the AWS ecosystem.<br> * Study the concept of Object Storage and how data is stored as Objects.<br> * Understand the differences between Object Storage, File Storage, and Block Storage.<br> * Explore the main components of S3, including Buckets, Objects, Object Keys, and Metadata.<br> * Study S3 Storage Classes and their differences in storage costs and data accessibility.<br> * Learn how Amazon S3 organizes and manages data using Buckets and Object Keys.<br> * Explore common applications of S3 for storing images, documents, backups, and website content. | 2026-11-16 | 2026-11-16 | [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Amazon S3 Storage Classes](https://aws.amazon.com/s3/storage-classes/) |
| 2 | * Learn how to create and manage S3 Buckets through the AWS Management Console.<br> * Study Bucket configuration options such as AWS Region, Object Ownership, and Block Public Access.<br> * Practice creating an S3 Bucket to store images and documents.<br> * Perform basic operations such as uploading, downloading, copying, and deleting Objects.<br> * Learn how to organize data using Prefixes and Object Keys.<br> * Explore S3 Versioning and how to manage different versions of an Object.<br> * Study data security mechanisms using IAM Policies and Bucket Policies.<br> * Practice checking access permissions and managing stored data within a Bucket. | 2026-11-17 | 2026-11-17 | [Creating S3 Buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html), [S3 Access Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-management.html) |
| 3 | * Learn the fundamentals of Content Delivery Networks (CDNs) and their role in distributing content over the Internet.<br> * Explore Amazon CloudFront and how it delivers content with low latency.<br> * Study the main components of CloudFront, including Distributions, Origins, and Edge Locations.<br> * Learn how CloudFront processes user requests and retrieves content from an Origin.<br> * Understand how Caching reduces the number of requests sent to the Origin.<br> * Become familiar with Cache Behaviors, Cache Policies, and Time to Live (TTL).<br> * Compare accessing content directly from S3 with accessing it through CloudFront.<br> * Explore common use cases of CloudFront for distributing images, documents, and static websites. | 2026-11-18 | 2026-11-18 | [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), [How CloudFront Works](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html) |
| 4 | * Learn the process of integrating Amazon S3 with CloudFront to distribute static content.<br> * Practice creating a CloudFront Distribution and selecting an S3 Bucket as the Origin.<br> * Study Origin Access Control (OAC) and its role in securing content stored in S3.<br> * Configure Bucket permissions to allow CloudFront to access the required Objects.<br> * Learn how to use a CloudFront Domain Name to access distributed content.<br> * Practice uploading HTML, CSS, and image files to S3.<br> * Test content accessibility through the CloudFront URL.<br> * Explore how to configure a Default Root Object to serve the homepage of a static website. | 2026-11-19 | 2026-11-19 | [CloudFront with Amazon S3](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.SimpleDistribution.html), [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| 5 | * Study how CloudFront caches content and updates cached files when the Origin changes.<br> * Learn about Cache Invalidation and how to remove outdated content from CloudFront Cache.<br> * Practice updating files stored in S3 and checking the content delivered through CloudFront.<br> * Explore HTTPS configurations and how CloudFront supports secure connections.<br> * Review Block Public Access settings and verify S3 access permissions through CloudFront.<br> * Practice testing a static website stored in S3 and distributed through CloudFront.<br> * Review the concepts of Object Storage, CDN, and data security mechanisms.<br> * Evaluate how S3 and CloudFront work together to store, protect, and distribute content on AWS. | 2026-11-20 | 2026-11-20 | [CloudFront Cache Invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html), [CloudFront HTTPS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https.html) |

### 3. Week 6 Achievements

* Understood the operation of how Amazon S3 uses the Object Storage model to store and manage data, including its essential components:
  * Buckets.
  * Objects.
  * Object Keys.
  * Storage Classes.

* Identified the differences between Object Storage, File Storage, and Block Storage, with a focus on their characteristics and practical use cases.

* Created and managed S3 Buckets by uploading, downloading, and deleting Objects, organizing files through Object Keys and Prefixes, and using S3 Versioning to maintain different versions of stored data.

* Examined the security features available in Amazon S3 to control access and protect stored resources:
  * IAM Policies.
  * Bucket Policies.
  * Block Public Access.
  * Object Ownership.

* Studied how Content Delivery Networks (CDNs) operate and how Amazon CloudFront distributes content through its main components:
  * Distributions.
  * Origins.
  * Edge Locations.
  * Cache and TTL.

* Configured Amazon CloudFront to deliver static content from an S3 Bucket, implemented Origin Access Control (OAC) to prevent direct access to S3, and verified content delivery using the CloudFront URL.

* Learned how Caching improves content delivery and how Cache Invalidation allows updated files in S3 to be reflected across CloudFront.

* Strengthened practical knowledge of integrating Amazon S3 with CloudFront to securely store, manage, and distribute static website content on AWS.