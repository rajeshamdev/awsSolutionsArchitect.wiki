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

## WHAT IS A CONTAINER?

While containers are often referred to as a new technology, the idea started in the 1970s with certain Linux kernels having the ability to separate their processes through isolation. `A container is a standardized unit that packages up your code and all of its dependencies`. This package is designed to run reliably on any platform, because the container creates its own independent environment. This makes it easy to carry workloads from one place to another, such as from development to production or from on-premises to the cloud.

## WHAT IS DOCKER?

`Docker is a popular container runtime that simplifies the management of the entire operating system stack needed for container isolation, including networking and storage. Docker makes it easy to create, package, deploy, and run containers.`

![VM vs Container](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/VMVsContainer.png)

Containers share the same operating system and kernel as the host they exist on, whereas virtual machines contain their operating system. Since each virtual machine has to maintain a copy of an operating system, there’s a degree of wasted space. A container is more lightweight. They spin up quicker, almost instantly. This difference in startup time becomes instrumental when designing applications that need to scale quickly during input/output (I/O) bursts. While containers can provide speed, virtual machines offer you the full strength of an operating system and offer more resources, like package installation, a dedicated kernel, and more.

## ORCHESTRATE CONTAINERS

In AWS, containers run on EC2 instances. For example, you may have a large instance and run a few containers on that instance. While running one instance is easy to manage, it lacks high availability and scalability. Most companies and organizations run many containers on many EC2 instances across several Availability Zones. If you’re trying to manage your compute at a large scale, you need to know:

* How to place your containers on your instances.
* What happens if your container fails.
* What happens if your instance fails.
* How to monitor deployments of your containers.

This coordination is handled by a container orchestration service. AWS offers two container orchestration services: 
* **Amazon Elastic Container Service (ECS**)
* **Amazon Elastic Kubernetes Service (EKS)**.

## MANAGE CONTAINERS WITH AMAZON ELASTIC CONTAINER SERVICE (AMAZON ECS)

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


## USE KUBERNETES WITH AMAZON ELASTIC KUBERNETES SERVICE (AMAZON EKS)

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


