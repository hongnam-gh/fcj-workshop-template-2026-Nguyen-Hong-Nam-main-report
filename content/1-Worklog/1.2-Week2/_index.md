
---
title: "Week 2 Worklog"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Week 2: Exploring and Implementing AWS Networking Infrastructure

**Duration: 19/10/2026 - 22/10/2026**

### 1. Week 2 Objectives

* Understand networking fundamentals and how network infrastructure is organized in a cloud computing environment.
* Explore Amazon Virtual Private Cloud (VPC) and learn how to create and manage an isolated network for deploying AWS resources.
* Gain a thorough understanding of IP addressing, CIDR, and subnetting.
* Understand the functionality and interaction of Internet Gateway, Route Table, and other network routing components.
* Explore network traffic control mechanisms through Security Groups and Network ACLs.
* Practice building, configuring, and testing the connectivity of a basic network environment on AWS.

### 2. Tasks to be carried out this week

| Day | Tasks | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Explore networking fundamentals and the role of networks in connecting AWS resources within a Cloud Computing environment. <br> - Study Amazon VPC, including how to create an isolated network and understand its scope within an AWS Region. <br> - Learn about IPv4 addressing, IP address ranges, and CIDR (Classless Inter-Domain Routing) notation. <br> - Explore how to select and allocate appropriate IP address ranges when designing a VPC. <br> - Understand Subnet concepts and the principles of dividing a network address range into smaller networks. | 19/10/2026 | 19/10/2026 | [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/) |
| 2 | - Explore the structure and operation of Public Subnets and Private Subnets. <br> - Understand the differences between these subnet types in terms of routing configuration and Internet connectivity. <br> - Study Internet Gateway (IGW), its role in connecting a VPC to the Internet, and the requirements for resources to communicate with external networks. <br> - Explore Route Tables, the components of routing rules (Routes), and how network traffic destinations are determined. <br> - Learn about Local Routes and Default Routes, distinguishing internal VPC traffic routing from outbound Internet traffic. | 20/10/2026 | 20/10/2026 | [VPC Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html), [Route Tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| 3 | - Study Security Groups and how they control network traffic through Inbound Rules and Outbound Rules. <br> - Explore common network protocols such as TCP, UDP, and ICMP, as well as commonly used ports including HTTP (80), HTTPS (443), and SSH (22). <br> - Understand the Stateful nature of Security Groups and how access control rules are applied to AWS resources. <br> - Study Network ACLs (NACLs) and how they use rules to allow or deny traffic at the Subnet level. <br> - Compare Security Groups and Network ACLs in terms of their scope, traffic filtering mechanisms, and rule management. <br> - Learn network access restriction principles to minimize potential security risks. | 21/10/2026 | 21/10/2026 | [VPC Security](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security.html), [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) |
| 4 | - **Hands-on Practice: Building AWS Network Infrastructure** <br> &emsp; + Create a VPC and configure its IPv4 CIDR address range. <br> &emsp; + Create Public and Private Subnets within the VPC. <br> &emsp; + Create an Internet Gateway and attach it to the VPC. <br> &emsp; + Create and configure Route Tables for each Subnet. <br> &emsp; + Configure Default Routes to direct Internet-bound traffic from the Public Subnet through the Internet Gateway. <br> &emsp; + Set up Security Groups with appropriate Inbound and Outbound Rules. <br> &emsp; + Explore and configure Network ACLs to control network traffic at the Subnet level. <br> - Verify the connectivity between network components and review the infrastructure configuration after deployment. <br> - Evaluate the network connectivity and security of the implemented environment. | 22/10/2026 | 22/10/2026 | [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |

### 3. Week 2 Achievements

* Understood the role of networking in Cloud Computing and how AWS organizes resources within an isolated network environment.

* Gained an understanding of Amazon VPC, including its structure, how it works, and how to choose IP address ranges using CIDR notation.

* Learned how to divide a network into Subnets and distinguish between Public and Private Subnets based on their purposes and Internet connectivity.

* Understood the roles of key networking and routing components and how they work together:
  * Internet Gateway (IGW).
  * Route Table.
  * Local Route.
  * Default Route.

* Learned how Security Groups and Network ACLs protect network resources, including how to control access through protocols, ports, and security rules:
  * Security Group (Stateful).
  * Network ACL (Stateless).

* Understood how VPC, Subnets, Internet Gateway, and Route Tables work together to provide network connectivity and routing.

* Practiced creating and configuring basic AWS networking resources through the AWS Management Console, including:
  * VPC.
  * Public Subnet.
  * Private Subnet.
  * Internet Gateway.
  * Route Table.
  * Security Group.

* Learned how to check routing configurations, security rules, and network connectivity after deployment.

* Built a foundation in AWS Networking to prepare for deploying and managing EC2 instances and Backend applications in the following weeks.