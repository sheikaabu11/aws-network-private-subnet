<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Creating a Private Subnet

**Project Link:** [View Project](http://nextwork.ai/projects/aws-networks-private)

**Author:** Sheika Abuthair  
**Email:** sheikaabuthaircyber11@gmail.com

---

## Creating a Private Subnet

![Image](http://nextwork.ai/compassionate_red_daring_abiu/uploads/aws-networks-private_afe1fdbd)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC (Virtual Private Cloud) is an AWS service that allows you to create a private, isolated network environment in the cloud where you can launch and manage resources like EC2 instances, databases, and applications.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create a custom cloud network environment. I created a VPC with a public subnet and private subnet, configured an Internet Gateway for public internet access, created separate route tables to control traffic flow, and set up security groups and network ACLs to manage and secure inbound and outbound traffic. This helped me understand how AWS resources are organized, isolated, and securely connected within a cloud network.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is...

### This project took me...

This Project took me 30 mins 

---

## Private vs Public Subnets

A public subnet is a subnet that has a route to the Internet Gateway, allowing resources inside it (like web servers) to communicate directly with the internet using public IP addresses. It is commonly used for resources that need to be accessible from outside, such as websites or applications.

A private subnet does not have a direct route to the Internet Gateway, so resources inside it cannot be accessed directly from the internet. It is used for internal resources like databases, backend servers, and application servers that need more security. Private resources can still access the internet for updates through services like a NAT Gateway, but external users cannot directly connect to them.

Private subnets exist to protect sensitive resources by keeping them isolated from direct internet access.

ublic subnet = route to Internet Gateway, Private subnet = no direct Internet Gateway route. They can share the same VPC, but their routing and access rules should be separate.

![Image](http://nextwork.ai/compassionate_red_daring_abiu/uploads/aws-networks-private_afe1fdbd)

---

## A dedicated route table

By default, the main route table of the VPC is associated with the private subnet when no custom route table is assigned.

We are setting up a new route table to create separate routing rules for the private subnet. The public subnet needs a route to the Internet Gateway for internet access, but the private subnet should not have direct internet access.

My private subnet's dedicated route table only has one inbound and one outbound rule that allows 

![Image](http://nextwork.ai/compassionate_red_daring_abiu/uploads/aws-networks-private_b4b904b5)

---

## A new network ACL

By default, the VPC’s default Network ACL (NACL) is associated with the private subnet.

When a subnet is created, it is automatically associated with the default NACL unless we create a custom NACL and explicitly associate it with that subnet. The default NACL allows all inbound and outbound traffic, while a custom NACL can be configured with specific security rules.

We are setting up a new Network ACL (NACL) to create separate security rules for the private subnet. A custom NACL allows us to control inbound and outbound traffic at the subnet level and provides an additional layer of security.

The inbound and outbound rules in the new NACL define what traffic is allowed or denied for the private subnet.

Inbound rules:
Allow incoming traffic from trusted sources (such as the VPC network or required internal resources) and deny unwanted external traffic.

Outbound rules:
Allow outgoing traffic required by resources in the private subnet, such as communication within the VPC or accessing the internet through a NAT Gateway if configured

![Image](http://nextwork.ai/compassionate_red_daring_abiu/uploads/aws-networks-private_1ed2cb07)

---

---
