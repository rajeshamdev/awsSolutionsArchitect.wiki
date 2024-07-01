

# Explore Databases on AWS

**Introduction**

Choosing a database used to be a straightforward decision. There were only a few options to choose from. In the past, you likely considered a few vendors and then inevitably chose one for all of your applications.

Businesses often selected the database technology they were going to use, even before they fully understood their use case. Since the 1970s, the database most commonly selected by businesses was a relational database.

**What is Relational Database?**

A relational database organizes data into tables. Data in one table can be linked to data in other tables to create relationships—hence, the relational part of the name.

A table stores data in rows and columns. A row, often called a record, contains all information about a specific entry. Columns describe attributes of that entry. Here’s an example of three tables in a relational database.

![Example](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/ExampleRDBMS.png)


This shows a table for books, a table for sales, and a table for authors. In the books table, each row includes the book ISBN, the title, the author, and the format. Each of these attributes is stored in its own column. The books table has something in common with the other two tables: the author attribute. That common column creates a relationship between the tables.

The tables, rows, columns, and relationships between them is referred to as a logical schema. With relational databases, a schema is fixed. Once the database is operational, it becomes difficult to change the schema. This requires most of the data modeling to be done upfront before the database is active.

**What is Relational Database Management System? **

A relational database management system (RDBMS) lets you create, update, and administer a relational database. Here are some common examples of relational database management systems:
 * MySQL
 * PostgresQL
 * Oracle
 * SQL server
 * Amazon Aurora

You communicate with most RDBMS by using Structured Query Language (SQL) queries. Here’s an example: _**SELECT * FROM table_name**_.

This query selects all of the data from a particular table. However, the real power of SQL queries is in creating more complex queries that let you pull data from several tables to piece together patterns and answers to business problems. For example, querying the sales table and the book table together to see sales in relation to an author’s books. This is made possible by a join, which we talk about next.


**Benefits of RDB**

There are many benefits to using a relational database. A few of them are listed here.
 * **Joins:** You can join tables, enabling you to better understand relationships between your data.
 * **Reduced redundancy:** You can store data in one table and reference it from other tables instead of saving the same data in different places.
 * **Familiarity:** Relational databases have been a popular choice since the 1970s. Due to this popularity, technical professionals often have familiarity and experience with this type of database.
 * **Accuracy:** Relational databases ensure that your data is persisted with high integrity and adheres to the _**ACID (atomicity, consistency, isolation, durability)**_ principle.

**Use Cases of RDB**

Much of the world runs on relational databases. In fact, they’re at the core of many mission-critical applications, some of which you may use in your day to day life. Here are some common use cases for relational databases. Applications that have a solid schema that doesn’t change often, such as:
 * Lift and shift applications that lifts an app from on-premises and shifts it to the cloud, with little or no modifications.

Applications that need persistent storage that follows the ACID principle, such as:
 * Enterprise Resource Planning (ERP) applications
 * Customer Relationship Management (CRM) applications
 * Commerce and financial applications

**Managed Vs Unmanaged DBs **

If you want to run a relational database on AWS, you first need to select how you want to run it: the unmanaged way or the managed way.

The paradigm of managed versus unmanaged services is similar to the Shared Responsibility Model. The Shared Responsibility Model distinguishes between AWS’s and the customer’s security responsibility over a service. Similarly, managed versus unmanaged can be understood as a tradeoff between convenience and control.

**On-Premises Database**

Let’s say you operate a relational database on-premises (in your own data center). In this scenario, you are responsible for all aspects of operation, including the security and electricity of the data center, the management of the host machine, the management of the database on that host, as well as optimizing queries and managing customer data. You are responsible for absolutely everything, which means you have control over absolutely everything.

**Unmanaged Database**

![Unmanaged](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/UnmanagedDB.png)

Now, let’s say you want to shift some of this work to AWS by running your relational database on Amazon EC2. If you host a database on Amazon EC2, AWS takes care of implementing and maintaining the physical infrastructure and hardware and installing the operating system of the EC2 instance. However, you’re still responsible for managing the EC2 instance, managing the database on that host, optimizing queries, and managing customer data.

This is what is often referred to as the unmanaged database option on AWS. AWS is responsible for and has control over the hardware and underlying infrastructure, and you are responsible and have control over management of the host and database.Managed Database

![Managed](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/ManagedDB.png)

If you want to shift even more of the work to AWS, you can use a managed database service. These services provide the setup of both the EC2 instance and the database, and they provide systems for high availability, scalability, patching, and backups. However, you’re still responsible for database tuning, query optimization, and of course, ensuring that your customer data is secure. This provides you ultimate convenience, but you have the least amount of control compared to the two previous options.

[AWS: What Is a Relational Database?](https://aws.amazon.com/relational-database/)

[AWS: Databases on AWS](https://aws.amazon.com/products/databases/)




# Amazon RDS (Relational Database Service)

Amazon RDS enables you to create and manage relational databases in the cloud without the operational burden of traditional database management. You can focus on the tasks that differentiate your application, instead of infrastructure-related tasks such as provisioning, patching, scaling, and restoring.  Amazon RDS supports most of the popular relational database management systems, ranging from commercial options, open source options, and even an AWS-specific option. Here are the supported Amazon RDS engines. 
 * **Commercial:** Oracle, SQL Server
 * **Open Source:** MySQL, PostgreSQL, MariaDB
 * **Cloud Native:** Amazon Aurora


# Engine Options

![RDS Engines](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/AWSRDSEngines.png)

**Note:** The cloud native option,** Amazon Aurora, is a MySQL and PostgreSQL-compatible database** built for the cloud. It is more durable, more available, and provides faster performance than the Amazon RDS version of MySQL and PostgreSQL. To learn more about Amazon Aurora, view the 


# DB Instances

Just like the databases that you would build and manage yourself, _**Amazon RDS is built off of compute and storage**_. **The compute portion is called the DB (database) instance, which runs the database engine.** Depending on the engine of the DB instance you choose, the engine will have different supported features and configurations. **A DB instance can contain multiple databases with the same engine**, and each database can contain multiple tables.  **Underneath the DB instance is an EC2 instance.** However, this instance is managed through the Amazon RDS console instead of the Amazon EC2 console. When you create your DB instance, you choose the instance type and size. Amazon RDS supports three instance families:
 * **Standard**: which include general-purpose instances
 * **Memory Optimized**: which are optimized for memory-intensive applications
 * **Burstable Performance**: which provides a baseline performance level, with the ability to burst to full CPU usage.

![DB Instance Size](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/DBInstance.png)

The DB instance you choose affects how much processing power and memory it has. Not all of the options are available to you, depending on the engine that you choose. You can find more information about the DB instance types in the resources section of this unit.  Much like a regular EC2 instance, the DB instance uses Amazon Elastic Block Store (EBS) volumes as its storage layer. You can choose between three types of EBS volume storage:
 * General purpose (SSD)
 * Provisioned IOPS (SSD)
 * Magnetic storage (not recommended)

![DB Storage](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/DBStorage.png)

# Amazon RDS in an Amazon Virtual Private Cloud

When you create a DB instance, you select the Amazon Virtual Private Cloud (VPC) that your databases will live in. Then, you select the subnets that you want the DB instances to be placed in. This is referred to as a DB subnet group. To create a DB subnet group, you specify:
 * The Availability Zones (AZs) that include the subnets you want to add
 * The subnets in that AZ where your DB instance are placed

The subnets you add should be private so they don’t have a route to the internet gateway. This ensures your DB instance, and the cat data inside of it, can only be reached by the app backend.  Access to the DB instance can be further restricted by using network access control lists (ACLs) and security groups. With these firewalls, you can control, at a granular level, what type of traffic you want to allow into your database.  Using these controls provide layers of security for your infrastructure. It reinforces that only the backend instances have access to the database.

# Use AWS Identity and Access Management (IAM) Policies to Secure Amazon RDS

Network ACLs and security groups allow you to dictate the flow of traffic. If you want to restrict what actions and resources your employees can access, you can use IAM policies.

# Back Up Your Data
You don’t want to lose any of that precious cat information. To take regular backups of your RDS instance, you can use: 
 * Automatic backups
 * Manual snapshots

# Automatic Backups 

Automated backups are turned on by default. This backs up your entire DB instance (not just individual databases on the instance), and your transaction logs. When you create your DB instance, you set a backup window that is the period of time that automatic backups occur. Typically, you want to set these windows during a time when your database experiences little activity because it can cause increased latency and downtime.  

You can retain your automated backups between 0 and 35 days. You might ask yourself, “Why set automated backups for 0 days?” The 0 days setting actually disables automatic backups from happening. Keep in mind that if you set it to 0, it will also delete all existing automated backups. This is not ideal, as the benefit of having automated backups is having the ability to do point-in-time recovery.    




# DB Options on AWS

* **Amazon RDS** and relational databases, and that was the default option for businesses for a long time. RDS option charges per hour of instance run time, so we will get charged for the running instances regardless of whether we're using it or not. 

* **Amazon DynamoDB** is a NoSQL database that is great for storing key value pairs or document data. This service works great at a massive scale and provides millisecond latency. It also charges based on the usage of the table and the amount of data that you are reading from the table, not by the hour or by the second. This is a better option for our simple employee lookup table.

* **Amazon DocumentDB**: It's great for content management, catalogs, or user profiles.

* **Amazon Neptune:**  a graph database engineered for social networking and recommendation engines, but it's also good for use cases like fraud detection

* **Amazon QLDB, or Quantum Ledger Databas**  supply chain that you have to track with assurances that nothing is lost, or you have a banking system or financial records that require 100% immutability. What you really need is an immutable ledger, It's an immutable system of record where any entry can never be removed, and therefore is great for industries that need to be audited for regulatory and compliance reasons. 


# Amazon DynamoDB


Amazon DynamoDB is a fully managed NoSQL database service that provides fast and predictable performance with seamless scalability. DynamoDB lets you offload the administrative burdens of operating and scaling a distributed database so that you don't have to worry about hardware provisioning, setup and configuration, replication, software patching, or cluster scaling. 

With DynamoDB, you can create database tables that can store and retrieve any amount of data and serve any level of request traffic. You can scale up or scale down your tables' throughput capacity without downtime or performance degradation. You can use the AWS Management Console to monitor resource utilization and performance metrics.

DynamoDB automatically spreads the data and traffic for your tables over a sufficient number of servers to handle your throughput and storage requirements, while maintaining consistent and fast performance. All of your data is stored on solid-state disks (SSDs) and is automatically replicated across multiple Availability Zones in an AWS Region, providing built-in high availability and data durability. 

## Core Components of Amazon DynamoDB

In DynamoDB, tables, items, and attributes are the core components that you work with. A table is a collection of items, and each item is a collection of attributes. DynamoDB uses primary keys to uniquely identify each item in a table and secondary indexes to provide more querying flexibility. 

The following are the basic DynamoDB components:
 * Tables – DynamoDB stores data in tables. A table is a collection of data. For example, see the example table called People that you could use to store personal contact information about friends, family, or anyone else of interest. You could also have a Cars table to store information about vehicles that people drive.

 * Items – Each table contains zero or more items. An item is a group of attributes that is uniquely identifiable among all of the other items. In a People table, each item represents a person. For a Cars table, each item represents one vehicle. Items in DynamoDB are similar in many ways to rows, records, or tuples in other database systems. In DynamoDB, there is no limit to the number of items you can store in a table.

 * Attributes – Each item is composed of one or more attributes. An attribute is a fundamental data element, something that does not need to be broken down any further. For example, an item in a People table contains attributes called PersonID, LastName, FirstName, and so on. For a Department table, an item might have attributes such as DepartmentID, Name, Manager, and so on. Attributes in DynamoDB are similar in many ways to fields or columns in other database systems.

## Security with Amazon DynamoDB

DynamoDB also offers encryption at rest, which eliminates the operational burden and complexity involved in protecting sensitive data. For more information, see [DynamoDB Encryption at Rest](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html).

Below you can find additional resources for learning about Amazon DynamoDB:[Introduction to Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)



Choosing the Right AWS Database Services

AWS has a variety of different database options for different use cases. Use the table below to get a quick look at the AWS database portfolio.  

|Database Type | Use Cases | AWS Service |
|--- | --- | --- |
| Relational | Traditional applications, ERP, CRM, e-commerce | Amazon RDS, Amazon Aurora, Amazon Redshift |
| Key-value | High-traffic web apps, e-commerce systems, gaming applications | Amazon DynamoDB |
| In-memory | Caching, session management, gaming leaderboards, geospatial applications | Amazon ElastiCache for Memcached, Amazon ElastiCache for Redis |
| Document | Content management, catalogs, user profiles | Amazon DocumentDB (with MongoDB compatibility) |
| Wide column | High-scale industrial apps for equipment maintenance, fleet management, and route optimization | Amazon Keyspaces (for Apache Cassandra) |
| Graph | Fraud detection, social networking, recommendation engines | Amazon Neptune |
| Time series | IoT applications, DevOps, industrial telemetry | Amazon Timestream |
| Ledger | Systems of record, supply chain, registrations, banking transactions | Amazon QLDB|



