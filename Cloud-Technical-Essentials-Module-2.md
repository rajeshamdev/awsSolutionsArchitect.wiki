[AWS Comoute](https://github.com/rajeshamdev/awsSolutionsArchitect/wiki/AWS-Compute)

[AWS Networking VPC](https://github.com/rajeshamdev/awsSolutionsArchitect/wiki/AWS-Networking)

# Compute

At a fundamental level, there are three types of compute options:
* virtual machines
* container services
* serverless. 

[AWS: Compute Services Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/compute-services.html)

[AWS: Compute on AWS](https://aws.amazon.com/products/compute/)

[AWS: AWS Compute Blog](https://aws.amazon.com/blogs/compute/)

# EC2 Instances Life Cycle

1. When you launch an instance, it enters the pending state (1). When the instance is pending, billing has not started. At this stage, the instance is preparing to enter the running state. Pending is where AWS performs all actions needed to set up an instance, such as copying the AMI content to the root device and allocating the necessary networking components.

1. When your instance is running (2), it's ready to use. **This is also the stage where billing begins**. As soon as an instance is running, you are then able to take other actions on the instance, such as reboot, terminate, stop, and stop-hibernate.

1. When you reboot an instance (3), it’s different than performing a stop action and then a start action. Rebooting an instance is equivalent to rebooting an operating system. The instance remains on the same host computer and maintains its public and private IP address, and any data on its instance store. It typically takes a few minutes for the reboot to complete. 

1. When you stop and start an instance (4), your instance may be placed on a new underlying physical server. Therefore, you lose any data on the instance store that were on the previous host computer. When you stop an instance, the instance gets a new public IP address but maintains the same private IP address.

1. When you terminate an instance (5), the instance store are erased, and you lose both the public IP address and private IP address of the machine. Termination of an instance means you can no longer access the machine.


**What Is the Difference Between Stop and Stop-Hibernate?**

1. When you stop your instance, it enters the stopping state, and then the stopped state. AWS does not charge usage or data transfer fees for your instance after you stop it, but storage for any Amazon EBS volumes is still charged. While your instance is in the stopped state, you can modify some attributes, like the instance type. When you stop your instance, the data stored in memory (RAM) is lost.

1. When you stop-hibernate your instance, AWS signals the operating system to perform hibernation (suspend-to-disk), which saves the contents from the instance memory (RAM) to the Amazon EBS root volume. Consider a scenario where you build a standard three tier application, where you have web servers, application servers and database servers. Turns out, the application you built becomes extremely popular. To relieve some stress on the database that supports your application, you want to implement a custom backend layer that caches database information in memory (RAM). You decide to run this custom backend caching solution on Amazon EC2. In this scenario, the stop-hibernate feature would be instrumental in persisting storage. It would prevent you from having to manually create scripts to save this RAM data before shutting down the server. 

**What Are the EC2 Pricing Options?**

1. **On-Demand Instances with Pay As You Go**

With On-Demand instances, you pay for compute capacity with no long-term commitments. Billing begins whenever the instance is running, and billing stops when the instance is in a stopped or terminated state. The price per second for a running On-Demand instance is fixed. For applications that require servers to be running all the time, you are less likely to benefit from the On-Demand pricing model, simply because there is no situation where you will need to turn servers off. For example, you might want the web server hosting the frontend of your corporate directory application to be running 24/7 so that users can access the website at any time. Even if there are no users connected to your website, you don’t want to shut down the servers supporting the site in case of potential user activity. In the case when servers cannot be stopped, consider using a Reserved Instance to save on costs. 

1. **Reserved Instances (RIs)** 

RIs provide you with a significant discount compared to On-Demand instance pricing. RIs provide a discounted hourly rate and an optional capacity reservation for EC2 instances. You can choose between three payment options: 
* All Upfront: All Upfront offers a higher discount than Partial Upfront instances
* Partial Upfront: Partial Upfront instances offer a higher discount than No Upfront
* No Upfront: No Upfront offers a higher discount than On-Demand

You can select either a 1-year or 3-year term for each of these options.

* On-Demand and No Upfront are similar since both do not require any upfront payment.
* When you choose an On-Demand instance, you stop paying for the instance when you stop or terminate the instance
* When you stop an RI, you still pay for it because you committed to a 1-year or 3-year term
* Reserved Instances are associated with an instance type and an Availability Zone depending on how you reserve it. The discount applied by a Reserved Instance purchase is not directly associated with a specific instance ID, but with an instance type. 

1. **Spot Instances Save on Costs**

Amazon EC2 Spot Instances allow you to take advantage of unused EC2 capacity in the AWS Cloud. They are available at up to a 90% discount compared to On-Demand prices. With Spot Instances, you set a limit on how much you would like to pay for the instance hour. This is compared against the current Spot price that AWS determines. If the amount you pay is more than the current Spot price and there is capacity, then you will receive an instance. While they are very promising from the billing perspective, there are some architectural considerations you will need to consider in order to use them effectively. One consideration is that your spot instance may be interrupted. For example, if AWS determines that capacity is no longer available for a particular spot instance or if the Spot price exceeds how much you are willing to pay, AWS will give you a 2-minute warning before it interrupts your instance. That means any application or workload that runs on a Spot instance must be able to be interrupted. Because of this unique consideration, inherently fault-tolerant workloads are typically good candidates to use with Spot instances. These include big data, containerized workloads, continuous integration/continuous delivery (CI/CD), web servers, high-performance computing (HPC), image and media rendering, or other test and development workloads.



# Container Services on AWS

AWS three main categories of compute - **virtual machines, containers, and serverless**. elopment, test, and production environments.

## What is a container?

While containers are often referred to as a new technology, the idea started in the 1970s with certain Linux kernels having the ability to separate their processes through isolation. `A container is a standardized unit that packages up your code and all of its dependencies`. This package is designed to run reliably on any platform, because the container creates its own independent environment. This makes it easy to carry workloads from one place to another, such as from development to production or from on-premises to the cloud.

## What is Docker?

`Docker is a popular container runtime that simplifies the management of the entire operating system stack needed for container isolation, including networking and storage. Docker makes it easy to create, package, deploy, and run containers.`

![VM vs Container](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/VMVsContainer.png)

Containers share the same operating system and kernel as the host they exist on, whereas virtual machines contain their operating system. Since each virtual machine has to maintain a copy of an operating system, there’s a degree of wasted space. A container is more lightweight. They spin up quicker, almost instantly. This difference in startup time becomes instrumental when designing applications that need to scale quickly during input/output (I/O) bursts. While containers can provide speed, virtual machines offer you the full strength of an operating system and offer more resources, like package installation, a dedicated kernel, and more.

## Orchestrate Containers

In AWS, containers run on EC2 instances. For example, you may have a large instance and run a few containers on that instance. While running one instance is easy to manage, it lacks high availability and scalability. Most companies and organizations run many containers on many EC2 instances across several Availability Zones. If you’re trying to manage your compute at a large scale, you need to know:

* How to place your containers on your instances.
* What happens if your container fails.
* What happens if your instance fails.
* How to monitor deployments of your containers.

This coordination is handled by a container orchestration service. AWS offers two container orchestration services: 
* **Amazon Elastic Container Service (ECS**)
* **Amazon Elastic Kubernetes Service (EKS)**.

## Manage Containers with Amazon Elastic Container Service(AMAZON ECS)

Amazon ECS is an end-to-end container orchestration service that allows you to quickly spin up new containers and manage them across a cluster of EC2 instances.

![ECS](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/ECS.png)

To run and manage containers, install the `Amazon ECS Container Agent` on your EC2 instances. This agent is open source and responsible for communicating back to the Amazon ECS service about cluster management details. You can run this agent on both Linux and Windows AMIs. An instance with the container agent installed is often called a `container instance`.

![ECS container agent](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/ECSAgent.png)

Once the Amazon ECS container instances are up and running, you can perform actions that include but are not limited to:
* launching and stopping containers
* getting cluster state
* scaling in and out
* scheduling the placement of containers across your cluster
* assigning permissions
* meeting availability requirements.

To prepare your application to run on Amazon ECS, you create a task definition. The task definition is a text file, in JSON format, that describes one or more containers. A task definition is similar to a blueprint that describes the resources you need to run that container, such as CPU, memory, ports, images, storage, and networking information.

Here is a simple task definition that you can use for your corporate director application. In this example, the runs on the Nginx web server.


    {    
     "family": "webserver",    
     "containerDefinitions": [ {        
          "name": "web",        
          "image": "nginx",        
          "memory": "100",        
          "cpu": "99"    
     } ],    
     "requiresCompatibilities": [ "FARGATE" ],    
     "networkMode": "awsvpc",    
     "memory": "512",    
     "cpu": "256"
    }


## User Kubernetes with Amazon EKS

Kubernetes is a portable, extensible, open source platform for managing containerized workloads and services. By bringing software development and operations together by design, Kubernetes created a rapidly growing ecosystem that is very popular and well established in the market. If you already use Kubernetes, you can use Amazon EKS to orchestrate these workloads in the AWS Cloud. Amazon EKS is conceptually similar to Amazon ECS, but there are some differences.

* An EC2 instance with the ECS Agent is called a **container instance**. In Amazon EKS, it is called a **worker node**.
* An ECS Container is called a **task**. In the Amazon EKS ecosystem, it is called a **pod**.
* While Amazon ECS runs on AWS native technology, Amazon EKS runs on top of Kubernetes.

If you have containers running on Kubernetes and want an advanced orchestration solution that can provide simplicity, high availability, and fine-grained control over your infrastructure, Amazon EKS is the tool for you.


[AWS: Containers on AWS](https://aws.amazon.com/containers/services/)

[Docker: What Is a Container?](https://www.docker.com/resources/what-container/)

[AWS: Amazon Elastic Container Service](https://aws.amazon.com/ecs/)

[Github: Amazon ECS Agent](https://github.com/aws/amazon-ecs-agent)

[AWS: Amazon ECS container instances](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-capacity.html)

[Coursera Course: Building Containerized Applications on AWS](https://www.coursera.org/learn/containerized-applications-on-aws)


# Serverless and AWS Lambda

If you run your code on Amazon EC2, AWS is responsible for the physical hardware and you are responsible for the logical controls, such as guest operating system, security and patching, networking, security, and scaling.

If you run your code in containers on Amazon ECS and Amazon EKS, AWS is responsible for more of the container management, such as deploying containers across EC2 instances and managing the container cluster. However, when running ECS or EKS on EC2, you are still responsible for maintaining the underlying EC2 instances. If you want to deploy your workloads and applications without having to manage any EC2 instances, you can do that on AWS with serverless compute.

## Go Serverless

Every definition of serverless mentions four aspects.

* No servers to provision or manage
* Scales with usage
* You never pay for idle resources
* Availability and fault tolerance are built-in

With serverless, spend time on the things that differentiate your application, rather than spending time on ensuring availability, scaling, and managing servers. AWS has several serverless compute options, including AWS Fargate and AWS Lambda.

## Explore Serverless Containers with AWS Fargate

Amazon ECS and Amazon EKS enable you to run your containers in two modes.
* Amazon EC2 mode
* AWS Fargate mode

**AWS Fargate** is a purpose-built serverless compute engine for containers. Fargate scales and manages the infrastructure, allowing developers to work on what they do best: application development. It achieves this by allocating the right amount of compute, eliminating the need to choose and handle EC2 Instances and cluster capacity and scaling. Fargate supports both Amazon ECS and Amazon EKS architecture and provides workload isolation and improved security by design.

AWS Fargate abstracts the EC2 instance so you’re not required to manage it. However, with AWS Fargate, you can use all the same ECS primitives, APIs, and AWS integrations. It natively integrates with AWS Identity and Access Management (IAM) and Amazon Virtual Private Cloud (VPC). Having native integration with Amazon VPC allows you to launch Fargate containers inside your network and control connectivity to your applications.

## Run your code on AWS Lambda

If you want to deploy your workloads and applications without having to manage any EC2 instances or containers, you can use AWS Lambda. AWS Lambda lets you run code without provisioning or managing servers or containers. You can run code for virtually any type of application or backend service, including data processing, real-time stream processing, machine learning, WebSockets, IoT backends, mobile backends, and web apps, like your corporate directory app!

AWS Lambda requires zero administration from the user. You upload your source code and Lambda takes care of everything required to run and scale your code with high availability. There are no servers to manage, bringing you continuous scaling with subsecond metering and consistent performance.

## How Lambda Works

There are three primary components of a Lambda function: 
* the trigger
* the code
* configuration.

The code is source code, that describes what the Lambda function should run. This code can be authored in three ways.
1. You create the code from scratch.
1. You use a blueprint that AWS provides.
1. You use same code from the AWS Serverless Application Repository, a resource that contains sample applications, such as Amazon Alexa Skill sample code, image resizing code, video encoding, and more.

When you create your Lambda function, you specify the runtime for your code to run in. There are built-in runtimes such as Python, Node.js, Ruby, Go, Java, .NET Core, or you can implement your Lambda functions to run on a custom runtime. The configuration of a Lambda function consists of information that describes how the function should run. In the configuration, you specify network placement, environment variables, memory, invocation type, permission sets, and other configurations. Triggers describe when the Lambda function should run. 

A trigger integrates your Lambda function with other AWS services, enabling you to run your Lambda function in response to certain API calls that occur in your AWS account. This makes you quicker to respond to events in your console without having to perform manual actions. All you need is the what, how, and when of a Lambda function to have functional compute capacity that runs only when you need it to.

## AWS Lambda function handler

The AWS Lambda function handler is the method in your function code that processes events. When your function is invoked, Lambda runs the handler method. When the handler exits or returns a response, it becomes available to handle another event. You can use the following general syntax when creating a function handler in Python:

     def handler_name(event, context):  ... return some_value

## Naming

The Lambda function handler name specified at the time you create a Lambda function is derived from the following: the name of the file in which the Lambda handler function is located the name of the Python handler function A function handler can be any name; however, the default on the Lambda console is lambda_function.lambda_handler. This name reflects the function name as lambda_handler, and the file where the handler code is stored in lambda_function.py. If you choose a different name for your function handler on the Lambda console, you must update the name on the Runtime settings pane.

## Billing Granularity

AWS Lambda lets you run code without provisioning or managing servers, and you pay only for what you use. You are charged for the number of times your code is triggered (requests) and for the time your code executes, rounded up to the nearest 1ms (duration). AWS rounds up duration to the nearest millisecond with no minimum execution time. With this pricing, it can be very cost effective to run functions whose execution time is very low, such as functions with durations under 100ms or low latency APIs. For more information, see 
[AWS News Blog](https://github.com/rajeshamdev/awsSolutionsArchitect/wiki/Cloud-Technical-Essentials-Module-2/_edit). 

## Source Code

You can find a tutorial on creating the AWS Lambda function as well as the code used in the AWS Lambda demo here: see 
[AWS News Blog](https://aws.amazon.com/blogs/compute/resize-images-on-the-fly-with-amazon-s3-aws-lambda-and-amazon-api-gateway/).

[AWS: AWS Serverless resources](https://aws.amazon.com/serverless/getting-started/?serverless.sort-by=item.additionalFields.createdDate&serverless.sort-order=desc)

[AWS: Building Applications with Serverless Architectures](https://aws.amazon.com/lambda/serverless-architectures-learn-more/)

[AWS: Best practices for organizing larger serverless applications](https://aws.amazon.com/blogs/compute/best-practices-for-organizing-larger-serverless-applications/)

[AWS: Managing AWS Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/lambda-functions.html)
[AWS: 10 Things Serverless Architects Should Know](https://aws.amazon.com/blogs/architecture/ten-things-serverless-architects-should-know/)

[AWS: AWS Alien Attack! A Serverless Adventure](https://alienattack.workshop.aws/)




# Networking on AWS

**What is Networking?**

Networking is how you connect computers around the world and allow them to communicate with one another. In this trail, you’ve already seen a few examples of networking. One is the AWS global infrastructure. AWS has created a network of resources using data centers, Availability Zones, and Regions.

## Networking Basics

Think about sending a letter. When sending a letter, there are three pieces of information you need:
* The payload or letter inside the envelope.
* The address of the sender in the From section.
* The address of the recipient in the To section.

Let’s go further. Each address must contain information such as:

Name of sender and recipient

Street

City

State or province

Zip, area, or postal code

Country

You need all parts of an address to ensure your letter gets to its destination. Without the correct address, postal workers are not able to properly deliver the message. In the digital world, computers handle the delivery of messages in a similar way. This is called routing.

**What are IP Addresses?** 

In order to properly route your messages to a location, you need an address. Just like each home has a mail address, each computer has an IP address. However, instead of using the combination of street, city, state, zip code, and country, the IP address uses a combination of bits, 0s and 1s. 

Here is an example of a 32-bit address in binary format:

![32 bit address in binary](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/32bitAddressBinary.png)

It’s called 32-bit because you have 32 digits.

**What is IPV4 Notation?**

Typically, you don’t see an IP address in this binary format. Instead, it’s converted into decimal format and noted as an Ipv4 address. 

In the diagram below, the 32 bits are grouped into groups of 8 bits, also called **octets**. Each of these groups is converted into decimal format separated by a period.

![32 bits grouped in 8 bits](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/32bitGroupedIn8Bits.png)

In the end, this is what is called an Ipv4 address. This is important to know when trying to communicate to a single computer. But remember, you’re working with a network. This is where CIDR Notation comes in.

**CIDR Notation**

192.168.1.30 is a single IP address. If you wanted to express IP addresses between the range of 192.168.1.0 and 192.168.1.255, how can you do that? 

One way is by using Classless Inter-Domain Routing (CIDR) notation. CIDR notation is a compressed way of specifying a range of IP addresses. Specifying a range determines how many IP addresses are available to you. 

CIDR notation looks like this:

![CIDR Notation](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/CIDR.png)


It begins with a starting IP address and is separated by a forward slash (the “/” character) followed by a number. The number at the end specifies how many bits of the IP address are fixed. In this example, the first 24 bits of the IP address are fixed. The rest are flexible.

![CIDR Detailed ](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/CIDRDetailed.png)

32 total bits subtracted by 24 fixed bits leaves 8 flexible bits. Each of these flexible bits can be either 0 or 1, because they are binary. That means you have two choices for each of the 8 bits, providing 256 IP addresses in that IP range. 

The higher the number after the /, the smaller the number of IP addresses in your network. For example, a range of 192.168.1.0/24 is smaller than 192.168.1.0/16. 

When working with networks in the AWS Cloud, you choose your network size by using CIDR notation. In AWS, the smallest IP range you can have is /28, which provides you 16 IP addresses. The largest IP range you can have is a /16, which provides you with 65,536 IP addresses.

[Stanford: Introduction to Computer Networking](https://web.stanford.edu/class/cs101/network-1-introduction.html)

[Ionos: CIDR: What is classless inter-domain routing?](https://www.ionos.com/digitalguide/server/know-how/cidr-classless-inter-domain-routing/)


# Intro to Amazon VPC (Virtual Private Cloud)

A VPC is an isolated network you create in the AWS cloud, similar to a traditional network in a data center. When you create a VPC, you need to choose three main things:
* The name of your VPC.
* A Region for your VPC to live in. Each VPC spans multiple Availability Zones within the Region you choose.
* An IP range for your VPC in CIDR notation. This determines the size of your network. Each VPC can have up to four /16 IP ranges.

Using this information, AWS will provision a network and IP addresses for that network.    

**Create a Subnet**

After you create your VPC, you need to create subnets inside of this network. Subnets are smaller networks inside your base network—or virtual area networks (VLANs) in a traditional, on-premises network. In an on-premises network, the typical use case for subnets is to isolate or optimize network traffic. In AWS, **subnets are used for high availability and providing different connectivity options for your resources**. When you create a subnet, you need to choose three settings:
* The VPC you want your subnet to live in, in this case VPC (10.0.0.0/16).
* The Availability Zone you want your subnet to live in, in this case AZ1.
* A CIDR block for your subnet, which must be a subset of the VPC CIDR block, in this case 10.0.0.0/24.

When you launch an EC2 instance, you launch it inside a subnet, which will be located inside the Availability Zone you choose.

**High Availability with A VPC**

When you create your subnets, keep high availability in mind. In order to maintain redundancy and fault tolerance, create at least two subnets configured in two different Availability Zones.   

As you learned earlier in the trail, it’s important to consider that “everything fails all the time.” In this case, if one of these AZs fail, you still have your resources in another AZ available as backup.   

![VPC](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/vpc-subnets.png)
  
**Reserved IPs**

For AWS to configure your VPC appropriately, AWS reserves five IP addresses in each subnet. These IP addresses are used for routing, Domain Name System (DNS), and network management.  

For example, consider a VPC with the IP range 10.0.0.0/22. The VPC includes 1,024 total IP addresses. This is divided into four equal-sized subnets, each with a /24 IP range with 256 IP addresses. Out of each of those IP ranges, there are only 251 IP addresses that can be used because AWS reserves five.  

![Reserved IPs ](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/ReservedIP.png)






Since AWS reserves these five IP addresses, it can impact how you design your network. A common starting place for those who are new to the cloud is to create a VPC with a IP range of /16 and create subnets with a IP range of /24. This provides a large amount of IP addresses to work with at both the VPC and subnet level. 

**Gateways**

1. **Internet Gateway**: To enable internet connectivity for your VPC, you need to create an internet gateway. Think of this gateway as similar to a modem. Just as a modem connects your computer to the internet, the internet gateway connects your VPC to the internet. Unlike your modem at home, which sometimes goes down or offline, an internet gateway is highly available and scalable. After you create an internet gateway, you then need to attach it to your VPC.  

1. **Virtual Private Gateway**: A virtual private gateway allows you to connect your AWS VPC to another private network. Once you create and attach a VGW to a VPC, the gateway acts as anchor on the AWS side of the connection. On the other side of the connection, you’ll need to connect a customer gateway to the other private network. A customer gateway device is a physical device or software application on your side of the connection. Once you have both gateways, you can then establish an encrypted VPN connection between the two sides. 

[AWS: VPC with public and private subnets (NAT)](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Scenario2.html)

[AWS: custom route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html#CustomRouteTables)

[AWS: Customer Gateway](https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html#CustomerGateway) 

[AWS: What Is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

[AWS: VPCs and subnets](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Subnets.html)


