
# Intro

Various tools available to design the AWS architectures. To view drawing and diagramming tools, see [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) and scroll down to the drawing and diagramming tools section.

**AWS Architecture Center**

The AWS Architecture Center provides reference architecture diagrams, vetted architecture solutions, Well-Architected best practices, patterns, icons, and more. This expert guidance was contributed by cloud architecture experts from AWS (including solutions architects and professional services consultants) and AWS Partners.

For examples from the AWS Architecture Center, see 
[AWS Architecture Center](https://aws.amazon.com/architecture/?cards-all.sort-by=item.additionalFields.sortDate&cards-all.sort-order=desc&awsf.content-type=*all&awsf.methodology=*all&awsf.tech-category=*all&awsf.industries=*all).

**AWS Well-Architected Framework**

As a solutions architect or cloud consultant, you might be asked to perform an AWS Well-Architected review in the future. For more information about the AWS Well-Architected Framework, see  [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)


# Compute on AWS

When you consider what compute service to use for a specific use case, you should ensure that you are current on any new AWS service or feature releases. To review a high-level overview of the different AWS compute services AWS, see 
[Compute on AWS - Compute for any workload](https://aws.amazon.com/products/compute/). 

## AWS Lambda

Lambda is a compute service that provides serverless compute functions that run in response to events or triggers. When an event or trigger is detected, a Lambda function is spun up in its own secure and isolated runtime environment, which is called an execution environment. Lambda functions can run for up to 15 minutes. Any processes that need longer than 15 minutes to run should use other compute services on AWS for hosting. Each execution environment stays active for a period of time, and then it shuts down on its own. 

When you use Lambda, you are responsible only for your code, which can make it easier to optimize for operational efficiency and low operational overhead. Lambda manages the compute fleet, which offers a balance of memory, CPU, network, and other resources to run your code. Because Lambda manages these resources, you can’t log in to compute instances or customize the operating system on the provided runtimes. Lambda performs operational and administrative activities on your behalf, including managing capacity, monitoring, and logging your Lambda functions.

If you need to manage your own compute resources, AWS has other compute services that can meet your needs. For example: EC2 offers a wide range of EC2 instance types to choose from. With Amazon EC2, you can customize operating systems, settings for network and security, and the entire software stack. You are responsible for provisioning capacity, monitoring fleet health and performance, and using Availability Zones for fault tolerance.

AWS Elastic Beanstalk is a service that you can use to deploy and scale applications on Amazon EC2. You retain ownership and full control over the underlying EC2 instances.

Lambda can be used for virtually any application or backend that requires compute and that runs in under 15 minutes. Common use cases are:
 * web backends
 * Internet of Things (IoT) backends
 * mobile backends
 * file or data processing
 * stream or message processing, and more

Lambda is a good choice for use cases where the requirements include reducing operational overhead, optimizing for cost, or optimizing for performance efficiency. Lambda works well for these use cases because it’s a managed service and you only pay for what you use. There are no idling resources when working with AWS Lambda, which means that each Lambda function is highly performant and cost efficient. 

To gain a deeper understanding of Lambda: [AWS Lambda FAQs](https://aws.amazon.com/lambda/faqs/).

To learn more about Lambda:  [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) or the [AWS Lambda Operator Guide](https://docs.aws.amazon.com/lambda/latest/operatorguide/intro.html).

To learn more about architecting and best practices for Lambda: [Architecture and Best Practices](https://docs.aws.amazon.com/lambda/latest/operatorguide/architecture-best-practice.html).

For a list of technical talks that cover Lambda: [AWS Lambda - Technical Talks](https://aws.amazon.com/lambda/resources/webinars-and-talks/).

For a list of technical tutorials that use Lambda:[AWS Lambda - Workshops & Tutorials](https://aws.amazon.com/lambda/resources/workshops-and-tutorials/).



## Amazon API Gateway

API Gateway is a fully managed service that makes it easier for developers to create, publish, maintain, monitor, and secure APIs at any scale. APIs act as the front door for applications, so that the applications can access data, business logic, or functionality from your backend services. By using API Gateway, you can create RESTful APIs and WebSocket APIs that enable real-time two-way communication applications. API Gateway supports containerized and serverless workloads, as well as web applications.

API Gateway handles all the tasks involved in accepting and processing up to hundreds of thousands of concurrent API calls, including traffic management, CORS support, authorization and access control, throttling, monitoring, and API version management. API Gateway has no minimum fees or startup costs. You pay for the API calls you receive and the amount of data transferred out and, with the API Gateway tiered pricing model, you can reduce your cost as your API usage scales.

For more information about Amazon API Gateway: [Amazon API Gateway ](https://aws.amazon.com/api-gateway/)

API Gateway FAQs: [Amazon API Gateway FAQs](https://aws.amazon.com/api-gateway/faqs/).


## Amazon EC2

Amazon EC2 is a service that provides resizable compute capacity in the cloud, which means that it provides virtual machines in the cloud. Amazon EC2 is a flexible service that offers multiple instance types, sizes, and pricing models to meet specific requirements. Because you can choose your operating system and configurations for your instance, you can configure Amazon EC2 to work with virtually any workload.

You can use Amazon EC2 when you want to run applications on AWS, but still want to retain control over the underlying infrastructure.

For a beginner tutorial about Amazon EC2: [Get started with Amazon EC2 Linux instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html).

To gain a deeper understanding of Amazon EC2: [What is Amazon EC2?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)

FAQs: [Amazon EC2 FAQs](https://aws.amazon.com/ec2/faqs/).



## AWS container services

Container management tools can be divided into three categories:
 * registry,
 * orchestration
 * compute

AWS offers services that give you a secure place to store and manage your container images, orchestration that manages when and where your containers run, and flexible compute engines to power your containers. AWS can help manage your containers and their deployments for you, so you don't have to worry about the underlying infrastructure. No matter what you're building, AWS makes it easy and efficient to build with containers.


## Amazon ECS

Amazon Elastic Container Service (Amazon ECS) is a fully managed container orchestration service that you can use to deploy, manage, and scale containerized applications. It integrates with the rest of the AWS Cloud to provide a secure and easy-to-use solution for running container workloads in the cloud or on-premises. Key features of Amazon ECS:

1. **Serverless by default with AWS Fargate:** Fargate is built into Amazon ECS, and it reduces the time you need to spend on managing servers, handling capacity planning, or figuring out how to isolate container workloads for security. With Fargate, you define your application’s requirements and select Fargate as your launch type in the console or AWS Command Line Interface (AWS CLI). Then, Fargate takes care of all the scaling and infrastructure management that’s needed to run your containers.

1. **Security and isolation by design:** Amazon ECS natively integrates with the tools you already trust for security, identity, and management and governance. This can help you get to production quickly and successfully. You can assign granular permissions for each of your containers, giving you a high level of isolation when you build your applications. You can launch your containers with the security and compliance levels that you have come to expect from AWS.

1. **Autonomous control plane operations:** Amazon ECS is a fully-managed container orchestration service, with AWS configuration and operational best practices built-in—with no control plane, nodes, or add-ons for you to manage. It natively integrates with both AWS and third-party tools to make it easier for teams to focus on building the applications, not the environment.


## Amazon EKS

Amazon Elastic Kubernetes Service (Amazon EKS) is a managed service that you can use to run Kubernetes on AWS without needing to install, operate, and maintain your own Kubernetes control plane or nodes. Kubernetes is an open-source system for automating the deployment, scaling, and management of containerized applications. Amazon EKS offers the following features:

It runs and scales the Kubernetes control plane across multiple AWS Availability Zones to ensure high availability.

It also automatically scales control plane instances based on load, detects and replaces unhealthy control plane instances, and provides automated version updates and patching for them.

It is integrated with many AWS services to provide scalability and security for your applications, including the following capabilities:
 * Amazon Elastic Container Registry (Amazon ECR for container images)
 * Elastic Load Balancing for load distribution
 * AWS Identity and Access Management (IAM) for authentication
 * Amazon Virtual Private Cloud (VPC) for isolation.

It runs up-to-date versions of Kubernetes, so you can use all of the existing plugins and tooling from the Kubernetes community. 

Applications that run on Amazon EKS are fully compatible with applications that run on any standard Kubernetes environment — it doesn’t matter whether they run in on-premises data centers or public clouds. This means that you can migrate any standard Kubernetes application to Amazon EKS with virtually no code modification.


## AWS Fargate

AWS Fargate is a technology that you can use with Amazon ECS to run containers without managing servers or clusters of EC2 instances. AWS Fargate reduces your need to provision, configure, or scale clusters of virtual machines to run containers. Thus, it also minimizes your need to choose server types, decide when to scale your clusters, or optimize cluster packing.

When you run your tasks and services with the Fargate launch type, you package your application in containers, specify the CPU and memory requirements, define networking and IAM policies, and launch the application. Each Fargate task has its own isolation boundary and doesn’t share the underlying kernel, CPU resources, memory resources, or elastic network interface with another task.

With Amazon ECS on AWS Fargate capacity providers, you can use both Fargate and Fargate Spot capacity with your Amazon ECS tasks. With Fargate Spot, you can run interruption-tolerant Amazon ECS tasks at a discounted rate, compared to the Fargate price. Fargate Spot runs tasks on spare compute capacity. When AWS needs the capacity back, your tasks will be interrupted with a 2-minute warning notice.

To learn more about Amazon EKS: [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html).

To learn more about AWS container services: [Containers on AWS.](https://aws.amazon.com/containers/services/)

To learn more about AWS Fargate: [Amazon ECS on AWS Fargate.](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)

For hands-on tutorials using Amazon ECS: [Amazon ECS Workshop.](https://ecsworkshop.com/)


# Databases on AWS


Databases are purpose-built on AWS, which means that each AWS database service is built for a specific use case or set of use cases. Using a database that is a best fit for the use case can save a lot of time in development hours. In the past, it was common to use relational databases for everything because they were the most commonly operated database on premises. With AWS, you can run different types of databases more easily without managing the infrastructure yourself. This can lead to making decisions that are more aligned with the use case and aren’t limited to in-house skill for database administration. 

DynamoDB is best fit for simple table looks without complex SQL queries or joins across tables. And the serverless nature of the table makes it easy to operate over time.

For a high-level overview of the AWS database services: [AWS Cloud Databases.](https://aws.amazon.com/products/databases/)


## Amazon Aurora

Amazon Aurora is a fully managed relational database engine that's compatible with MySQL and PostgreSQL. You can use the code, tools, and applications for your existing MySQL and PostgreSQL databases with Aurora. 

As an enterprise-level database, Aurora can — with some workloads — deliver up to `five times the throughput of MySQL and up to three times the throughput of PostgreSQL` without requiring changes to most of your existing applications.

Aurora includes a high-performance storage subsystem. Its MySQL-compatible and PostgreSQL-compatible database engines are customized to take advantage of that fast, distributed storage. The underlying storage grows automatically as needed. `An Aurora cluster volume can grow to a maximum size of 128 tebibytes (TiB)`. Aurora also automates and standardizes database clustering and replication, which are typically among the most challenging aspects of database configuration and administration.

Aurora is part of the managed database service Amazon Relational Database Service (Amazon RDS). Amazon RDS is a web service that makes it easier to set up, operate, and scale a relational database in the cloud. Aurora Serverless v2 is an on-demand, automatic scaling configuration for Aurora. 

Aurora Serverless v2 helps automate the processes of monitoring the workload and adjusting the capacity for your databases. Capacity is adjusted automatically based on application demand. You're charged only for the resources that your database clusters consume. Thus, Aurora Serverless v2 can help you to stay within budget and reduce the need to pay for computer resources that you don't use.

This type of automation is especially valuable for multitenant databases, distributed databases, development and test systems, and other environments with highly variable and unpredictable workloads.

For more information on Amazon Aurora Serverless: [Using Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html).

Tutorials for Amazon Aurora: [Getting started with Amazon Aurora](https://aws.amazon.com/rds/aurora/getting-started/).


## Amazon RDS Proxy

By using Amazon RDS Proxy, your applications can pool and share database connections to improve their ability to scale. RDS Proxy makes applications more resilient to database failures by automatically connecting to a standby DB instance, while preserving application connections. By using RDS Proxy, you can also enforce AWS Identity and Access Management (IAM) authentication for databases, and securely store credentials in AWS Secrets Manager.

With RDS Proxy, you can handle unpredictable surges in database traffic that otherwise might cause issues because of oversubscribing connections or creating new connections at a fast rate. RDS Proxy establishes a database connection pool and reuses connections in this pool without the memory and CPU overhead of opening a new database connection each time. To protect the database against oversubscription, you can control the number of database connections that are created.

RDS Proxy queues or throttles application connections that can't be served immediately from the pool of connections. Although latencies might increase, your application can continue to scale without abruptly failing or overwhelming the database.

For more information about Amazon RDS Proxy: [Using Amazon RDS Proxy.](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)


## Amazon DynamoDB


Amazon DynamoDB is a fully managed NoSQL database service that provides fast and predictable performance with seamless scalability. By using DynamoDB, you can offload the administrative burdens of operating and scaling a distributed database so that you can reduce your need to handle hardware provisioning, setup and configuration, replication, software patching, or cluster scaling. DynamoDB also offers encryption at rest, which reduces your operational burden and the complexity involved in protecting sensitive data. 

With DynamoDB, you can create database tables that can store and retrieve virtually any amount of data and serve virtually any level of request traffic. You can scale up or scale down your tables' throughput capacity with minimal downtime or performance degradation.

If you are an application developer, you might have some experience using a relational database management system (RDBMS) and Structured Query Language (SQL). As you begin working with Amazon DynamoDB, you will encounter many similarities, but also many things that are different. 

NoSQL is a term used to describe nonrelational database systems that are highly available, scalable, and optimized for high performance. Instead of the relational model, NoSQL databases (such as DynamoDB) use alternate models for data management, such as key-value pairs or document storage. 

In DynamoDB, tables, items, and attributes are the core components that you work with. A table is a collection of items, and each item is a collection of attributes. DynamoDB uses primary keys to uniquely identify each item in a table, and secondary indexes to provide more querying flexibility. You can use DynamoDB Streams to capture data modification events in DynamoDB tables.

For more information about Amazon DynamoDB: [What is Amazon DynamoDB?](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)

FAQs: [Amazon DynamoDB FAQs](https://aws.amazon.com/dynamodb/faqs/).

For more information about Amazon DynamoDB data modeling: [Example of modeling relational data in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql-B.html).

For hands-on learning with Amazon DynamoDB: [Hands-on labs for DynamoDB](https://amazon-dynamodb-labs.com/hands-on-labs.html).


## Amazon DynamoDB Streams

DynamoDB Streams captures a time-ordered sequence of item-level modifications in any DynamoDB table, and stores this information in a log for up to 24 hours. Applications can access this log and view the data items as they appeared, before and after they were modified, in near-real time. Encryption at rest encrypts the data in DynamoDB streams. DynamoDB Streams helps ensure the following:
 * Each stream record appears exactly one time in the stream
 * For each item that is modified in a DynamoDB table, the stream records appear in the same sequence as the actual modifications to the item.

DynamoDB Streams writes stream records in near-real time so that you can build applications that consume these streams and take action based on the contents. You can enable a stream on a new table when you create it by using the AWS Command Line Interface (AWS CLI) or one of the AWS SDKs. You can also enable or disable a stream on an existing table, or change the settings of a stream. DynamoDB Streams operates asynchronously, so table performance isn’t affected if you enable a stream. All data in DynamoDB Streams is subject to a 24-hour lifetime. You can retrieve and analyze the last 24 hours of activity for any given table. However, data that is older than 24 hours is susceptible to trimming (removal) at any moment.

More information about Amazon DynamoDB Streams: [Change data capture for DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)

Tutorial to process DynamoDB streams with an AWS Lambda function: [Tutorial: Process new items with DynamoDB Streams and Lambda](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.Tutorial.html)


# Event-Driven Architectures on AWS

An event-driven architecture uses events to invoke and communicate between decoupled services. It’s a common architecture in modern applications that are built with microservices. An event is a change in state, or an update, such as placing an item in a shopping cart on an ecommerce website. Events can either carry the state (the item purchased, its price, and a delivery address) or events can be identifiers (a notification that an order was shipped).

Event-driven architectures have three key components: `event producers, event routers, and event consumers`. A producer publishes an event to the router, which filters and pushes the events to consumers. Producer services and consumer services are decoupled, which means that they can be scaled, updated, and deployed independently.

The following diagram shows an example of an event-driven architecture for an ecommerce site. By using this architecture, the site can react to changes from various sources during times of peak demand, without crashing the application or overprovisioning resources.

![Ecommerce](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/EcommerceApp-EventDrivenArch.png)

For more information about event-driven architectures, see 
[What is an Event-Driven Architecture?](https://aws.amazon.com/event-driven-architecture/)


## Amazon EventBridge compared to Amazon SNS

You can use both Amazon EventBridge and Amazon Simple Notification Service (Amazon SNS) to develop event-driven applications. Your choice will depend on your specific needs. 

We recommend EventBridge when you want to build an application that reacts to events from software as a service (SaaS) applications or AWS services. EventBridge is the only event-based service that integrates directly with third-party SaaS AWS Partners. EventBridge also automatically ingests events from over 90 AWS services without requiring developers to create any resources in their account. In addition, EventBridge uses a defined, JSON-based structure for events, and you can also select events to forward to a target by creating rules that are applied across the entire event body. EventBridge currently supports over 15 AWS services as targets, including AWS Lambda, Amazon Simple Queue Service (Amazon SQS), Amazon SNS, Amazon Kinesis Data Streams, and Amazon Kinesis Data Firehose, and more. At launch, EventBridge has limited throughput (see the service limits), which can be increased on request. It also has a typical latency of about half a second.

We recommend Amazon SNS when you want to build an application that reacts to high throughput or low-latency messages that are published by other applications or microservices. Amazon SNS provides nearly unlimited throughput. You can also use it for applications that need very high fan-out (thousands or millions of endpoints). Messages are unstructured and can be in any format. Amazon SNS supports forwarding messages to six different types of targets, including AWS Lambda, Amazon SQS, HTTP/S endpoints, Short Message Service (SMS), mobile push, and email. The typical latency of Amazon SNS typical is under 30 milliseconds. A range of AWS services—more than 30, including Amazon Elastic Compute Cloud (Amazon EC2), Amazon Simple Storage Service (Amazon S3), and Amazon Relational Database Service (Amazon RDS)—send SNS messages by configuring the service to send them.


## Amazon EventBridge


EventBridge is a serverless event bus service that you can use to connect your applications with data from various sources. EventBridge delivers a stream of real-time data from your applications, software as a service (SaaS) applications, and AWS services to targets such as AWS Lambda functions, HTTP invocation endpoints using API destinations, or event buses in other AWS accounts.

EventBridge receives an event, which is an indicator of a change in environment. EventBridge then applies a rule to route the event to a 
[target](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-targets.html)
. Rules match events to targets based on either the structure of the event (which is called an event pattern), or on a schedule. For example, when an EC2 instance changes from pending to running, you can have a rule that sends the event to a Lambda function.

For more information about events: [Amazon EventBridge events](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-events.html)

Information about rules: [Amazon EventBridge rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html)

Information about event patterns: [Amazon EventBridge event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html)

All events that come to EventBridge are associated with an event bus. Rules are tied to a single event bus, so they can only be applied to events on that event bus. Your account has a default event bus, which receives events from AWS services. You can also create custom event buses to send or receive events from a different account or Region.

Information about event buses: [Amazon EventBridge event buses](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html)

![eventBridge](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/EventBridge.png)


More information about Amazon EventBridge: [Amazon EventBridge FAQs](https://aws.amazon.com/eventbridge/faqs/)

[What is Amazon EventBridge?](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)


## Amazon SNS

Amazon SNS is a managed service that provides message delivery from publishers to subscribers (which are also known as producers and consumers). Publishers communicate asynchronously with subscribers by sending messages to a topic, which is a logical access point and communication channel. Clients can subscribe to the SNS topic and receive published messages by using a supported endpoint type, such as Amazon Kinesis Data Firehose, Amazon SQS, AWS Lambda, HTTP, email, mobile push notifications, and mobile text messages through Short Message Service (SMS).

Service Update: Amazon SNS now supports payload-based message filtering 
[click here](https://aws.amazon.com/blogs/compute/introducing-payload-based-message-filtering-for-amazon-sns/)
 for more information.



![SNS](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/SNS.png)


Amazon SNS:[Amazon SNS FAQs](https://aws.amazon.com/sns/faqs/)


[What is Amazon SNS?](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)

For a tutorial on how to set up an Amazon SNS topic: [Getting started with Amazon SNS.](https://docs.aws.amazon.com/sns/latest/dg/sns-getting-started.html#step-create-queue)



# Decoupling Solutions on AWS

A loosely coupled architecture minimizes the bottlenecks caused by synchronous communication, latency, and I/O operations. `Amazon Simple Queue Service (Amazon SQS) and AWS Lambda are often used to implement asynchronous communication` between different services. You should consider using this pattern if you have the following requirements:
 * You want to create loosely coupled architecture
 * All operations don’t need to be completed in a single transaction, and some operations can be asynchronous
 * The downstream system can’t handle the incoming transactions per second (TPS) rate. The messages can be written to the queue and processed based on the availability of resources


A disadvantage of this pattern is that the actions of business transactions are synchronous. Even though the calling system receives a response, some part of the transaction might still continue to be processed by downstream systems.

For more information: [Patterns for integrating microservices](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-integrating-microservices/integrating-patterns.html).

## Building storage-first applications

Building a storage-first application can help an application be more reliable when working with events. You can read more about this topic in the blog post [Building storage-first serverless applications with HTTP APIs service integrations](https://aws.amazon.com/blogs/compute/building-storage-first-applications-with-http-apis-service-integrations/).

## Amazon SQS

Amazon SQS is a fully managed, message queuing service that you can use to decouple and scale microservices, distributed systems, and serverless applications. Amazon SQS reduces the complexity and overhead associated with managing and operating message-oriented middleware, so developers can focus on differentiating work. By using Amazon SQS, you can send, store, and receive messages between software components at virtually any volume, without losing messages or requiring other services to be available.

When you [create](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-create-queue.html) or 
[edit](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-edit-queue.html) a queue, you can configure the following parameters:
 * `Visibility timeout`: The length of time that a message received from a queue (by one consumer) won't be visible to the other message consumers
 * `Message retention period`: The amount of time that Amazon SQS retains messages that remain in the queue. By default, the queue retains messages for 4 days. You can configure a queue to retain messages for up to 14 days
 * `Delivery delay`: The amount of time that Amazon SQS will delay before it delivers a message that is added to the queue. For more information: [Amazon SQS delay queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-delay-queues.html)
 * `Maximum message size`: The maximum message size for the queue
 * `Receive message wait time`: The maximum amount of time that Amazon SQS waits for messages to become available after the queue gets a receive request
 * `Enable content-based deduplication`: Amazon SQS can automatically create deduplication IDs based on the body of the message
 * `Enable high throughput FIFO`: This feature enables high throughput for messages in the queue. Choosing this option changes the related options (deduplication scope and FIFO throughput limit) to the required settings for enabling high throughput for FIFO queues
 * `Redrive allow policy`: This policy defines which source queues can use this queue as the dead-letter queue. 

## Short polling compared to long polling

When you consume messages from a queue by using short polling, Amazon SQS samples a subset of its servers (based on a weighted random distribution) and returns messages from only those servers. Thus, a particular ReceiveMessage request might not return all of your messages. However, if you have fewer than 1,000 messages in your queue, a subsequent request will return your messages. If you keep consuming from your queues, Amazon SQS samples all of its servers, and you receive all of your messages.

The following diagram shows the short-polling behavior of messages returned from a standard queue after one of your system components makes a receive request. Amazon SQS samples several of its servers (in gray) and returns messages A, C, D, and B from these servers. Message E isn't returned for this request, but it's returned for a subsequent request.

![SQS](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/SQS.png)

When the wait time for the ReceiveMessage API action is greater than 0, long polling is in effect. The maximum long polling wait time is 20 seconds. Long polling helps reduce the cost of using Amazon SQS by reducing the number of empty responses (when there are no messages available for a ReceiveMessage request) and false empty responses (when messages are available, but aren't included in a response).

For information about enabling long polling for a new or existing queue using the Amazon SQS console: [Configuring queue parameters (console)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-queue-parameters.html)

For best practices: [Setting up long polling](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/working-with-messages.html#setting-up-long-polling)

**Long polling offers the following benefits:**
 * Reduces empty responses by letting Amazon SQS wait until a message is available in a queue before it sends a response. Unless the connection times out, the response to the ReceiveMessage request contains at least one of the available messages, up to the maximum number of messages specified in the ReceiveMessage action. In rare cases, you might receive empty responses even when a queue still contains messages, especially if you specify a low value for the ReceiveMessageWaitTimeSeconds parameter

* Reduces false empty responses by querying all—instead of a subset of—Amazon SQS servers

* Returns messages as soon as they become available.

More information about Amazon SQS: [What is Amazon Simple Queue Service?](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) OR 
[Amazon SQS FAQs](https://aws.amazon.com/sqs/faqs/).

For a tutorial about setting up Amazon SQS to invoke Lambda functions: [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)




# Architecture Optimizations

## Caching for Amazon DynamoDB by using Amazon DynamoDB Accelerator:

To improve Amazon DynamoDB performance to microsecond latency, look into using Amazon DynamoDB Accelerator (DAX): DAX is a fully managed, highly available, in-memory [cache](https://aws.amazon.com/caching/) for DynamoDB that’s designed to deliver up to a 100-times performance improvement—from milliseconds to microseconds — even at millions of requests per second.

DAX does the heavy lifting that’s required to add in-memory acceleration to your DynamoDB tables—and developers don’t need to manage cache invalidation, data population, or cluster management.

A benefit of using DAX is that you don’t need to modify the application logic because DAX is compatible with existing DynamoDB API calls.

DAX is designed to run within an Amazon Virtual Private Cloud (Amazon VPC) environment. Amazon VPC defines a virtual network that closely resembles a traditional data center. With a VPC, you have control over its IP address range, subnets, routing tables, network gateways, and security settings. You can launch a DAX cluster in your virtual network, and control access to the cluster by using Amazon VPC security groups.

![DAX Image](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/DynamoDAX.png)




## Optimizing AWS Lambda

### AWS Lambda Power Tuning:

To fine-tune the memory or power configuration for your AWS Lambda functions to potentially increase performance and lower costs.

[AWS Lambda Power Tuning](https://github.com/alexcasalboni/aws-lambda-power-tuning) is an open-source tool that helps you visualize and fine-tune the memory or power configuration of Lambda functions. It runs in your own AWS account, and it supports three optimization strategies: cost, speed, and balanced.

AWS Lambda Power Tuning is a state machine that’s powered by AWS Step Functions. It helps you optimize your Lambda functions for cost or performance in a data-driven way. The state machine is designed to be easy to deploy and fast to execute. Also, it's language agnostic, so you can optimize any Lambda functions in your account.

To work with AWS Lambda Power Turning, you provide a Lambda function Amazon Resource Name (ARN) as input. The state machine then invokes that function with multiple power configurations (from 128 MB to 10 GB — you decide which values). Then, it analyzes all the execution logs and suggests the best power configuration to minimize cost or maximize performance.

Note that the input function will run in your AWS account, which means that it will perform HTTP requests, SDK calls, cold starts, and so on. The state machine also supports cross-Region invocations, and you can enable parallel execution to generate results in a few seconds.

The state machine generates a visualization of average cost and speed for each power configuration.

For example, the following diagram shows results for two CPU-intensive functions, which become both cheaper and faster with more power.

![powertools](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/powerTuning.png)



For more information: [AWS Lambda Power Tuning](https://github.com/alexcasalboni/aws-lambda-power-tuning)


### AWS Lambda Powertools

Another suite of tools called AWS Lambda Powertools to optimize your Lambda functions and use best practices. AWS Lambda Powertools is a suite of utilities for AWS Lambda functions that is designed to make it easier to adopt best practices such as tracing, structured logging, custom metrics, idempotency, batching, and more. 

For more information: [AWS Lambda Powertools](https://awslabs.github.io/aws-lambda-powertools-python/latest/)


### AWS Lambda execution environment reuse

Another optimization technique is to move certain initialization tasks in your code so they are outside the handler. These tasks can then be reused across invocations (which is also known as execution environment reuse).

You can take advantage of execution environment reuse to improve the performance of your function. To do this, initialize SDK clients and database connections outside of the function handler, and cache static assets locally in the /tmp directory. Subsequent invocations that are processed by the same instance of your function can reuse these resources. This reuse saves cost by reducing function run time. 

To avoid potential data leaks across invocations, don’t use the execution environment to store user data, events, or other information with security implications. If your function relies on a mutable state that can’t be stored in memory within the handler, consider creating a separate function or separate versions of a function for each user.

To learn more: [Best practices for working with AWS Lambda.](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)

Resources
For more information about how to optimize serverless applications for cost: [Building well-architected serverless applications: Optimizing application costs](https://aws.amazon.com/blogs/compute/building-well-architected-serverless-applications-optimizing-application-costs/)
 in the AWS Compute Blog.

For more information about well-architected serverless applications: [Serverless Applications Lens - AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html?did=wp_card&trk=wp_card)








# Design a web backend solution for a travel website

You are a solutions architect who is working with a customer, a startup travel company, to design solutions on AWS to meet their business needs. The startup has a travel website that helps users search for deals on flights and hotels based on data that the user inputs on the website. Currently, the code for the startup’s application has been written and they want to host a web backend for one of their APIs, which is used for making queries against their data. This web backend must accept requests from external clients that make HTTPS calls. The clients will make GET requests from the frontend. These requests will require complex Structured Query Language (SQL) queries against the data. The customer plans to use a relational database, such as MySQL, to store this data. This customer also wants to use serverless technologies when possible.

Write a few paragraphs that answer the following questions:
1. What components are needed to host a web backend on AWS? (For example: compute service, database service, or others)
1. What AWS services would you consider using to build this solution?
1. What follow-up questions would you ask this customer to get more information about their requirements so that you could better determine which services to choose? 


![ABC](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/Exercise1_ArchitectingSolutions.html)


