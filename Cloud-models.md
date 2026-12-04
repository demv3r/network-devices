# CompTIA Network+ - Cloud Models Notes

## What is Cloud Computing?

Cloud computing provides on-demand access to computing resources over a network.

Instead of purchasing and maintaining your own infrastructure, resources are provided by a cloud service provider and can be scaled as needed.

### Advantages

- Reduced capital expenses (CapEx)
- Rapid deployment
- Scalability
- High availability
- Geographic redundancy
- Pay-as-you-go pricing

### Common Cloud Providers

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)
- Oracle Cloud Infrastructure (OCI)

---

# Cloud Deployment Models

Cloud deployment models describe **who owns and manages the infrastructure**.

## Public Cloud

A public cloud is owned and operated by a third-party cloud provider.

Resources are shared among multiple customers (multi-tenant environment).

### Characteristics

- Provider owns infrastructure
- Accessible over the Internet
- Highly scalable
- Pay-as-you-go pricing

### Examples

- AWS
- Microsoft Azure
- Google Cloud

### Advantages

✅ Low startup cost

✅ Highly scalable

✅ No hardware maintenance

### Disadvantages

❌ Less control over infrastructure

❌ Potential compliance concerns

---

## Private Cloud

A private cloud is dedicated to a single organization.

Infrastructure may be hosted:
- On-premises
- In a provider's data center

### Characteristics

- Single-tenant environment
- Greater control
- Custom security policies

### Examples

- VMware vSphere
- Microsoft Hyper-V
- OpenStack

### Advantages

✅ Increased security

✅ Full control

✅ Easier compliance management

### Disadvantages

❌ Higher cost

❌ More administrative overhead

---

## Hybrid Cloud

A hybrid cloud combines:

- Private cloud
- Public cloud

Resources and workloads can move between environments.

### Example

A company hosts sensitive databases in a private cloud but runs public-facing web applications in AWS.

### Advantages

✅ Flexibility

✅ Cost optimization

✅ Data control

### Disadvantages

❌ More complex management

❌ Additional networking requirements

---

## Community Cloud

A cloud environment shared by organizations with similar requirements.

### Examples

- Government agencies
- Healthcare organizations
- Research institutions

### Advantages

✅ Shared costs

✅ Shared compliance standards

### Disadvantages

❌ Less flexibility

❌ Shared governance

---

# Cloud Service Models

Cloud service models describe **what the provider manages versus what the customer manages**.

---

# Infrastructure as a Service (IaaS)

The cloud provider supplies:

- Physical servers
- Storage
- Networking
- Virtualization

The customer manages:

- Operating systems
- Applications
- Security configurations

### Examples

- Amazon EC2
- Azure Virtual Machines
- Google Compute Engine

### Analogy

Renting a vacant apartment.

You provide:
- Furniture
- Appliances
- Decorations

The owner provides:
- Building
- Utilities
- Structure

---

# Platform as a Service (PaaS)

The provider manages:

- Hardware
- Operating system
- Middleware
- Runtime environment

The customer manages:

- Applications
- Data

### Examples

- Google App Engine
- Azure App Service
- AWS Elastic Beanstalk

### Analogy

Renting a furnished apartment.

You only bring your belongings.

---

# Software as a Service (SaaS)

The provider manages everything.

Users simply access the application.

### Examples

- Microsoft 365
- Salesforce
- Gmail
- Dropbox

### Customer Responsibility

- User accounts
- Data access permissions
- Application configuration

### Analogy

Staying in a hotel.

Everything is provided for you.

---

# Shared Responsibility Model

Cloud providers and customers share responsibility for security.

### Provider Responsibilities

- Physical security
- Power
- Cooling
- Hardware
- Hypervisor

### Customer Responsibilities

- User accounts
- Passwords
- Permissions
- Data security
- Device security

### Exam Tip

**The customer is always responsible for their data.**

---

# Scalability

## Vertical Scaling (Scale Up)

Increase resources on an existing server.

Examples:

- More RAM
- More CPU
- Faster storage

### Advantages

✅ Simple

### Disadvantages

❌ Hardware limits

---

## Horizontal Scaling (Scale Out)

Add additional servers.

Examples:

- Adding web servers behind a load balancer

### Advantages

✅ Better fault tolerance

✅ Greater scalability

### Disadvantages

❌ More complex

---

# Elasticity

The ability to automatically scale resources up or down based on demand.

### Example

An online store increases resources during Black Friday and reduces them afterward.

### Benefits

- Cost savings
- Improved performance

---

# High Availability

Systems remain available even when components fail.

Techniques include:

- Redundant servers
- Multiple availability zones
- Load balancing
- Database replication

---

# Multi-Tenancy

Multiple customers share the same cloud infrastructure while remaining logically separated.

### Example

Many organizations using Microsoft 365 share Microsoft's infrastructure but cannot access each other's data.

---

# Measured Service

Cloud providers monitor resource consumption and charge accordingly.

### Common Billing Metrics

- CPU usage
- Memory usage
- Storage usage
- Network bandwidth

### Benefits

✅ Pay only for what you use

✅ Easy resource tracking

---

# CompTIA Network+ Exam Memorization Table

| Cloud Model | What It Means | Example |
|------------|---------------|----------|
| Public Cloud | Shared cloud operated by provider | AWS |
| Private Cloud | Dedicated cloud for one organization | VMware |
| Hybrid Cloud | Public + Private cloud | AWS + On-Prem |
| Community Cloud | Shared cloud for similar organizations | Government cloud |

---

| Service Model | Customer Manages | Provider Manages |
|---------------|------------------|------------------|
| IaaS | OS, Apps, Data | Hardware, Network, Virtualization |
| PaaS | Apps, Data | Hardware, OS, Runtime |
| SaaS | Data, Users | Everything else |

---

# Quick Exam Memory Trick

### Deployment Models

- **Public** = Everyone shares
- **Private** = Only one organization
- **Hybrid** = Mix of public and private
- **Community** = Shared by similar organizations

### Service Models

- **IaaS** = Manage the OS
- **PaaS** = Deploy the app
- **SaaS** = Use the software

### Scaling

- **Scale Up** = Bigger server
- **Scale Out** = More servers

### Elasticity

- Automatic scaling based on demand

### Multi-Tenancy

- Multiple customers share infrastructure

### Shared Responsibility

- Provider secures the cloud
- Customer secures their data
