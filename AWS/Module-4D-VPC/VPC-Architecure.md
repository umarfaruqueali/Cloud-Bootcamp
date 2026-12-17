
# AWS VPC — Complete Architecture & Networking Guide

## 1. Overview

Amazon VPC (Virtual Private Cloud) is a logically isolated virtual network in AWS where we launch and manage resources such as EC2 instances, databases and other services.

### Lab Configuration

| Component | Configuration |
|---|---|
| Region | ap-south-2 (Hyderabad) |
| VPC | cloud-bootcamp-vpc |
| VPC CIDR | 10.0.0.0/16 |
| Public Subnet | 10.0.1.0/24 |
| Private Subnet | 10.0.2.0/24 |
| Internet Gateway | cloud-bootcamp-igw |
| Public EC2 Private IP | 10.0.1.136 |
| Web Server | Nginx |
| Public Route | 0.0.0.0/0 → IGW |
| Private Route | 10.0.0.0/16 → local |

## 2. Complete VPC Architecture

```text
                    INTERNET
                        |
                     Browser
                        |
                 Internet Gateway
                        |
        +--------------------------------+
        |       VPC: 10.0.0.0/16         |
        |                                |
        |       PUBLIC SUBNET            |
        |       10.0.1.0/24              |
        |                                |
        |  Public Route Table            |
        |  0.0.0.0/0 → IGW               |
        |  10.0.0.0/16 → Local           |
        |                                |
        |  NACL → Security Group         |
        |            |                   |
        |       Public EC2               |
        |       Nginx Web Server         |
        |       10.0.1.136 (Private IP)  |
        |                                |
        |       PRIVATE SUBNET           |
        |       10.0.2.0/24              |
        |                                |
        |  Private Route Table           |
        |  10.0.0.0/16 → Local           |
        |                                |
        |  NACL → Security Group         |
        |            |                   |
        |       Private EC2              |
        |       Database Server         |
        |       No Public IPv4           |
        |                                |
        +--------------------------------+
```

The public EC2 can also act as a Bastion Host when configured for secure administrative access.

## 3. VPC Components

### VPC
- Provides an isolated network in AWS.
- CIDR defines the private IP address range.
- Our VPC uses 10.0.0.0/16.

### Subnets
A subnet divides a VPC into smaller IP ranges.

**Public Subnet**
- Has a route to an Internet Gateway.
- Can host public-facing resources such as web servers and load balancers.
- Resources need public IPv4 addresses for direct IPv4 internet communication.

**Private Subnet**
- Has no direct route to an Internet Gateway.
- Used for databases and internal application servers.
- Resources normally have private IP addresses only.

### Internet Gateway (IGW)
- Attached to a VPC.
- Enables internet connectivity for resources with suitable routing and public IP addressing.
- Performs public IPv4 and private IPv4 address mapping for internet communication.

### Route Tables
Route tables determine where network traffic is directed.

Public route table:
- 10.0.0.0/16 → local
- 0.0.0.0/0 → Internet Gateway

Private route table:
- 10.0.0.0/16 → local

The local route allows communication within the VPC.

### NAT Gateway
- Allows resources in private subnets to initiate outbound internet connections.
- Does not allow unsolicited inbound internet connections.
- Usually deployed in a public subnet.
- Private route table uses 0.0.0.0/0 → NAT Gateway.
- Incurs charges, so remove it when not required for practice.

## 4. Security Components

### Security Groups (SG)
- Operate at the network interface / instance level.
- Stateful firewall.
- Support allow rules only.
- Return traffic for permitted connections is automatically allowed.

Example:
- HTTP TCP 80 → 0.0.0.0/0
- SSH TCP 22 → Trusted administrator IP /32
- Private database SSH → Bastion Security Group, if SSH administration is required.

### Network ACL (NACL)
- Operates at subnet level.
- Stateless firewall.
- Supports both allow and deny rules.
- Inbound and outbound rules are evaluated separately.
- Rules are evaluated in ascending order; first matching rule applies.

### SG vs NACL

| Feature | Security Group | NACL |
|---|---|---|
| Level | Instance/ENI | Subnet |
| Stateful | Yes | No |
| Rules | Allow only | Allow and Deny |
| Evaluation | All applicable rules | Lowest rule number first |
| Return traffic | Automatically allowed | Must be explicitly allowed |

Both SG and NACL must permit traffic.

## 5. Incoming Traffic Flow

Example: Browser requests a website hosted on EC2 using HTTP port 80.

1. Browser sends an HTTP request to the EC2 public IPv4 address.
2. Internet Gateway receives the traffic and maps the public IPv4 destination to the EC2 private IPv4.
3. VPC delivers the packet to the destination subnet.
4. NACL checks inbound rules.
5. Security Group checks inbound rules.
6. EC2 receives the request.
7. Nginx processes the request and generates an HTTP response.

Flow:

Browser → Internet → IGW → VPC delivery → NACL inbound → SG inbound → EC2 → Nginx

## 6. Outgoing Traffic Flow

1. Nginx generates an HTTP response.
2. Security Group permits response traffic because it is stateful.
3. NACL evaluates outbound rules. It must allow the response traffic.
4. Route table selects the next hop using the destination IP.
5. Default route 0.0.0.0/0 sends internet-bound traffic to the IGW.
6. IGW maps the EC2 private source IPv4 to its public IPv4.
7. Response travels through the internet to the browser.

Flow:

EC2 → SG stateful response → NACL outbound → Route Table → IGW → Internet → Browser

Important:
- Route tables select the next hop; they do not authorize traffic.
- Security Groups and NACLs control whether traffic is permitted.
- NACLs must allow the required return traffic, including relevant ephemeral ports.

## 7. Public and Private EC2 Architecture

### Public EC2
- Located in public subnet.
- Has private IP and public IPv4 for direct internet communication.
- Public route table directs internet traffic to IGW.
- Can host Nginx or another web server.

### Private EC2
- Located in private subnet.
- Has private IP only.
- No direct internet route through IGW.
- Can host databases or internal application services.
- Can use NAT Gateway for outbound internet access if required.

## 8. Bastion Host Architecture

A Bastion Host is a secure entry point used to administer resources in a private subnet.

Our public EC2 can act as a Bastion Host.

```text
Administrator Laptop
        |
     SSH (22)
        |
Public EC2 / Bastion
        |
     SSH (22)
   Private IP
        |
Private EC2 / Database
```

Security configuration:
- Bastion SG allows SSH only from trusted administrator IP.
- Private EC2 SG allows SSH from Bastion SG.
- Private EC2 does not need a public IPv4 address.

Alternative access methods:
- AWS Systems Manager Session Manager.
- Site-to-Site VPN or Client VPN.

## 9. Common Troubleshooting Checklist

If an EC2 instance is unreachable, check:

1. Is the EC2 instance running?
2. Is it in the correct subnet?
3. Does the subnet use the intended route table?
4. Is the IGW attached to the VPC?
5. Does the public route table contain 0.0.0.0/0 → IGW?
6. Does the instance have a public IPv4 address?
7. Does the Security Group allow the required inbound port?
8. Does the NACL allow inbound and outbound traffic?
9. Is the web server running?
10. Is the correct public IP and port being used?

Common mistakes:
- Launching instances in the wrong subnet.
- Forgetting subnet route table associations.
- Missing public IPv4 addresses.
- Opening SSH to 0.0.0.0/0 unnecessarily.
- Confusing Security Groups with NACLs.
- Forgetting NACL return traffic.
- Leaving NAT Gateways running and incurring charges.

## 10. Important Ports

| Port | Protocol / Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 3389 | RDP |

## 11. Interview Questions

**Q1. What is an Amazon VPC?**

A logically isolated virtual network in AWS where we launch and manage cloud resources.

**Q2. Difference between public and private subnets?**

A public subnet has a route to an Internet Gateway. A private subnet does not have a direct route to an Internet Gateway.

**Q3. What does an Internet Gateway do?**

It enables communication between a VPC and the internet when routing, addressing and security requirements are satisfied.

**Q4. When do you need a NAT Gateway?**

When resources in private subnets need to initiate outbound internet connections without being directly reachable from the internet.

**Q5. Difference between Security Groups and NACLs?**

Security Groups are stateful and operate at instance/network-interface level. NACLs are stateless and operate at subnet level.

**Q6. What happens if a route table has no default internet route?**

The subnet cannot use that route table to send internet-bound traffic to the internet. Local VPC communication can still work.

**Q7. How does a request reach EC2 in a public subnet?**

The request reaches the IGW, is mapped to the instance's private IPv4, passes subnet NACL and instance Security Group checks, and reaches EC2.

**Q8. Why is a public IPv4 address required?**

For direct IPv4 internet communication through an Internet Gateway, the instance needs a public IPv4 address.

**Q9. Can a private EC2 access the internet?**

Yes, through a NAT Gateway or another suitable outbound connectivity method, provided routing and security are configured.

**Q10. Can a Security Group deny traffic?**

No. Security Groups support allow rules only. NACLs support both allow and deny rules.

**Q11. Why are NACLs stateless?**

They evaluate inbound and outbound traffic independently. Return traffic must be explicitly allowed.

**Q12. What is a Bastion Host?**

A hardened server that provides controlled administrative access to instances in private subnets.

**Q13. What is the purpose of the local route?**

It enables communication between resources within the VPC CIDR.

**Q14. Does attaching an IGW automatically make every subnet public?**

No. The subnet's associated route table must contain a route to the IGW, and instances need appropriate public addressing and security rules.

**Q15. Why might HTTP work but SSH fail?**

The Security Group or NACL may allow TCP 80 but not TCP 22, or the SSH source IP may not match the permitted CIDR.

## 12. AWS CLI Quick Reference

```bash
# List VPCs
aws ec2 describe-vpcs

# List subnets
aws ec2 describe-subnets

# List route tables
aws ec2 describe-route-tables

# List Internet Gateways
aws ec2 describe-internet-gateways

# List Security Groups
aws ec2 describe-security-groups

# List Network ACLs
aws ec2 describe-network-acls

# List EC2 instances
aws ec2 describe-instances
```

These are AWS CLI commands, not Linux shell networking commands.

## 13. Final Memory Box

- VPC = Your isolated AWS network.
- Subnet = Smaller network inside VPC.
- Public subnet = Route to IGW.
- Private subnet = No direct IGW route.
- IGW = Internet connectivity and public IPv4 mapping.
- NAT Gateway = Outbound internet access for private resources.
- Route Table = Selects traffic destination/next hop.
- Security Group = Stateful, instance/ENI-level.
- NACL = Stateless, subnet-level.
- Bastion Host = Controlled SSH entry point.
- Local Route = Communication within VPC.
- 0.0.0.0/0 = All IPv4 destinations.

---

**Module 4D — VPC, Subnets & Networking: Completed**

