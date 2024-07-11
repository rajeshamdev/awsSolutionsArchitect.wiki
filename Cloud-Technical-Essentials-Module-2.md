[AWS Comoute](https://github.com/rajeshamdev/awsSolutionsArchitect/wiki/AWS-Compute)

[AWS Networking VPC](https://github.com/rajeshamdev/awsSolutionsArchitect/wiki/AWS-Networking)


**Networking Summary:**

Amazon Virtual Private Cloud (Amazon VPC) enables you to launch AWS resources into a virtual network that you’ve defined. This virtual network closely resembles a traditional network that you’d operate in your own data center, with the benefits of using the scalable infrastructure of AWS.

An Internet gateway is a horizontally scaled, redundant, and highly available VPC component that allows communication between your VPC and the internet. It supports IPv4 and IPv6 traffic. It does not cause availability risks or bandwidth constraints on your network traffic.

After creating a VPC, you add subnets. Each subnet resides entirely within one Availability Zone and cannot span multiple Availability Zones. A subnet is a range of IP addresses in your VPC. You can launch AWS resources into a specified subnet. Use a public subnet for resources that must be connected to the internet, and a private subnet for resources that won’t be connected to the Internet. You will not use private subnets in this lab.
