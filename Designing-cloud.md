# Designing the Cloud

## Cloud Computing Overview

Cloud computing allows organizations to deploy one or multiple applications on virtualized infrastructure instead of relying entirely on physical hardware.

### Key Benefits
- **Scalability**: Scale resources up or down as needed.
- **Global Accessibility**: Applications can be accessed anywhere in the world.
- **Cost Efficiency**: Pay only for the resources used.
- **High Availability**: Resources can be distributed across multiple locations.

### Example

Instead of deploying:

- 100 physical servers

Organizations can deploy:

- 1 powerful physical server
- Running 100 virtual servers (VMs) using a **hypervisor**

Benefits:
- Reduced hardware costs
- Lower power consumption
- Less physical space required
- Easier management

---

# Hypervisors and Virtualization

A **hypervisor** is software that creates and manages virtual machines (VMs).

Examples:
- VMware ESXi
- Microsoft Hyper-V
- KVM

A hypervisor allows multiple virtual servers to run on a single physical server.

---

# Network Function Virtualization (NFV)

Traditionally, networking services required dedicated hardware appliances.

Examples:
- Routers
- Switches
- Firewalls
- Load Balancers

With **Network Function Virtualization (NFV)**, these services can run as software-based virtual appliances.

### Benefits
- Faster deployment
- Lower hardware costs
- Easier management
- Improved scalability

### Examples of Virtualized Functions
- Routing
- Switching
- Load Balancing
- Firewalls
- VPN Concentrators

Deployment is often possible with only a few clicks through a cloud management console.

---

# Connecting to the Cloud

## Virtual Private Cloud (VPC)

A **Virtual Private Cloud (VPC)** is a logically isolated network within a public cloud provider.

### Benefits
- Security
- Scalability
- Cost efficiency
- Network segmentation

### Features
- Custom IP addressing
- Controlled access
- Resource isolation
- Flexible architecture

---

## Multiple VPCs

Organizations often deploy multiple VPCs for:

- Production
- Development
- Testing
- Disaster Recovery

### Transit Gateway

A **Transit Gateway** acts as a centralized cloud router that connects multiple VPCs and networks together.

Benefits:
- Centralized routing
- Simplified management
- Scalable connectivity

---

## VPN Connections

A **Virtual Private Network (VPN)** creates a secure, encrypted connection between:

- On-premises networks
- Branch offices
- Remote users
- Cloud environments

Traffic is protected while traversing public networks.

---

## Internet Gateway

An **Internet Gateway (IGW)** enables communication between a VPC and the public Internet.

### Use Cases
- Public websites
- Web applications
- Public APIs

Without an Internet Gateway, Internet users cannot access resources hosted inside the VPC.

---

# NAT Gateway

## Network Address Translation (NAT)

A **NAT Gateway** allows resources in a private subnet to initiate outbound Internet connections while preventing inbound Internet connections.

### Example

```text
Private Server
      ↓
NAT Gateway
      ↓
Internet
```

### Benefits

✅ Outbound Internet access

✅ Increased security

✅ No direct inbound Internet access

---

# VPC Endpoints

A **VPC Endpoint** enables private communication between a VPC and supported cloud services without using:

- The Internet
- NAT Gateway
- VPN
- Internet Gateway

### Benefits

- Improved security
- Reduced latency
- Lower NAT data transfer costs
- Traffic remains on the cloud provider's private network

### Example

```text
EC2 Instance
      ↓
VPC Endpoint
      ↓
Amazon S3
```

Traffic never traverses the public Internet.

### Common Services Accessed Through VPC Endpoints

- Amazon S3
- DynamoDB
- CloudWatch
- Secrets Manager
- AWS KMS

---

# Security Groups and Network ACLs

Security Groups and Network Access Control Lists (NACLs) act as firewalls in cloud environments.

---

## Security Groups

Security Groups are **stateful** virtual firewalls that control inbound and outbound traffic for cloud instances.

### Characteristics

- Applied to instances or network interfaces
- Stateful
- Controls inbound and outbound traffic
- Filters traffic using IP addresses, protocols, and ports

---

## Network ACLs (NACLs)

Network ACLs are **stateless** firewalls applied at the subnet level.

### Characteristics

- Applied to subnets
- Stateless
- Supports allow and deny rules
- Acts as an additional security layer

---

# Traffic Filtering

## Layer 3 (Network Layer)

Uses:

- IPv4 addresses
- IPv6 addresses
- Individual host addresses
- Subnet ranges

Example:

```text
192.168.1.10
```

---

## Layer 4 (Transport Layer)

Uses:

- TCP ports
- UDP ports

### Common Ports

| Service | Port |
|----------|--------|
| HTTP | TCP 80 |
| HTTPS | TCP 443 |
| SSH | TCP 22 |
| DNS | UDP/TCP 53 |
| RDP | TCP 3389 |

---

# CIDR Block Notation

**CIDR (Classless Inter-Domain Routing)** is used to define IP address ranges.

### Examples

| CIDR Block | Number of Addresses |
|------------|---------------------|
| 192.168.1.0/24 | 256 |
| 10.0.0.0/16 | 65,536 |
| 172.16.0.0/12 | 1,048,576 |

### Example Security Rule

Allow HTTPS access from an entire subnet:

```text
Source: 192.168.1.0/24
Protocol: TCP
Port: 443
Action: Allow
```

This permits all devices in the subnet to access the resource using HTTPS.

---

# Quick Exam Summary

| Component | Purpose |
|------------|----------|
| Hypervisor | Creates and manages virtual machines |
| NFV | Virtualizes network functions and devices |
| VPC | Private, isolated cloud network |
| Transit Gateway | Connects multiple VPCs |
| VPN | Secure connection between networks |
| Internet Gateway | Enables public Internet access |
| NAT Gateway | Provides outbound Internet access for private resources |
| VPC Endpoint | Private access to cloud services |
| Security Group | Stateful firewall for instances |
| Network ACL | Stateless firewall for subnets |
| CIDR | Defines IP address ranges |

---

# Memory Tricks

- **Internet Gateway** → Public access
- **NAT Gateway** → Private resources can go out only
- **VPC Endpoint** → Private access to cloud services
- **Transit Gateway** → Connects VPCs together
- **VPN** → Securely connects remote networks
- **Security Group** → Firewall for instances
- **Network ACL** → Firewall for subnets
