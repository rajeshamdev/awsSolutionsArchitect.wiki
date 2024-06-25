

# What is the Cloud? 

Cloud computing is the on-demand delivery of IT resources over the internet with pay-as-you-go pricing. You no longer have to manage and maintain your own hardware in your own data centers. Companies like AWS own and maintain these data centers and provide virtualized data center technologies and services to users over the internet.

**Benefits of Cloud Computing**:

1. **Pay as you go**:  pay only when you use computing resources, and pay only for how much you use.

1. **Benefit from massive economies of scale**: Because usage from hundreds of thousands of customers is aggregated in the cloud, AWS can achieve higher economies of scale, which translates into lower pay as-you-go prices.

1. **Stop guessing capacity**: You can access as much or as little capacity as you need, and scale up and down as required with only a few minutes notice.

1. **Increase speed and agility**: IT resources are only a click away, which means that you reduce the time to make those resources available to your developers from weeks to just minutes. This results in a dramatic increase in agility for the organization since the cost and time it takes to experiment and develop is significantly lower.

1. **Stop spending money running and maintaining data centers**: Focus on projects that differentiate your business, not the infrastructure. Cloud computing lets you focus on your customers, rather than on the heavy lifting of racking, stacking, and powering physical infrastructure. This is often referred to as undifferentiated heavy lifting.

1. **Go global in minutes**: Easily deploy your application in multiple Regions around the world with just a few clicks. This means you can provide lower latency and a better experience for your customers at a minimal cost.


# AWS Global Infrastructure

In AWS, physical infrastructure makes up the AWS Global Infrastructure, in the form of Availability Zones and Regions.

**Regions**:

Regions are geographic locations worldwide where AWS hosts its data centers. Regions are independent from one another - this means that your data is not replicated from one Region to another, without your explicit consent and authorization. Each Region has minimum of 3 AZs.

Consider four main aspects when deciding which AWS Region to host your applications and workloads: latency, price, service availability, and compliance.

1. **Latency**: If your application is sensitive to latency, choose a Region that is close to your user base. This helps prevent long wait times for your customers. Synchronous applications such as gaming, telephony, WebSockets, and IoT are significantly affected by higher latency, but even asynchronous workloads, such as ecommerce applications, can suffer from an impact on user connectivity.

1. **Price**: Due to the local economy and the physical nature of operating data centers, prices may vary from one Region to another. The pricing in a Region can be impacted by internet connectivity, prices of imported pieces of equipment, customs, real estate, and more. Instead of charging a flat rate worldwide, AWS charges based on the financial factors specific to the location.

1. **Service availability**: Some services may not be available in some Regions. The AWS documentation provides a table containing the Regions and the available services within each one.

1. **Data compliance**: Enterprise companies often need to comply with regulations that require customer data to be stored in a specific geographic territory. If applicable, you should choose a Region that meets your compliance requirements.


**AVAILABILITY ZONES**

Inside every Region is a cluster of Availability Zones (AZ). An AZ consists of one or more data centers with redundant power, networking, and connectivity. These data centers operate in discrete facilities with undisclosed locations. They are connected using redundant high-speed and low-latency links. AZs also have a code name. Since they’re located inside Regions, they can be addressed by appending a letter to the end of the Region code name.

AZs in Region are under 100 km or 60 miles from each other.

# Security and the AWS Shared Responsibility Model

![Shared Responsibility Model](https://github.com/rajeshamdev/awsSolutionsArchitect/blob/main/images/sharedRespModel.png)

**WHAT IS AWS RESPONSIBLE FOR?**

AWS is responsible for security of the cloud. This means AWS is required to protect and secure the infrastructure that runs all the services offered in the AWS Cloud. AWS is responsible for:

Protecting and securing AWS Regions, Availability Zones, and data centers, down to the physical security of the buildings

Managing the hardware, software, and networking components that run AWS services, such as the physical server, host operating systems, virtualization layers, and AWS networking components

The level of responsibility AWS has depends on the service. AWS classifies services into three different categories. The following table provides information about each, as well as the AWS responsibility.


# References

1. [AWS repost - Questions on services](https://repost.aws/)

1. [AWS: Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)

1. [AWS: AWS Regions and Availability Zones](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/)

1. [AWS: AWS service endpoints](https://docs.aws.amazon.com/general/latest/gr/rande.html)

1. [AWS Command Line Interface](https://aws.amazon.com/cli/)

1. [Tools to Build on AWS](https://aws.amazon.com/developer/tools/)


