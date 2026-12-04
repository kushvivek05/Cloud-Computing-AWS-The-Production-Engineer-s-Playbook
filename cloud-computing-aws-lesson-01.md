# Cloud Computing & AWS – The Production Engineer's Playbook

> **CHAPTER 01 · CLOUD COMPUTING FUNDAMENTALS**
>
> # Lesson 01: Introduction to Cloud Computing

![Cloud computing architecture diagram showing users, internet, cloud servers, and data centers](images/cloud-computing-architecture.png)

## 1. What is Cloud Computing?

Cloud computing is the delivery of computing resources over the internet, allowing individuals and organizations to use infrastructure, platforms, and software without purchasing and maintaining their own physical server infrastructure.

In simple terms:

Instead of buying physical servers, installing operating systems, configuring networking, maintaining storage, and managing data centers yourself, you rent computing resources from a cloud service provider such as Amazon Web Services (AWS).

You pay for the resources you consume, depending on the pricing model.

### Why do we need cloud computing?

Imagine you are developing a PHP-based application with:

- PHP application server.
- MySQL database.
- File storage.
- Networking and security.
- Backup and monitoring.

In traditional computing, you would need to purchase physical servers, arrange networking, maintain hardware, handle failures, and manage infrastructure.

With cloud computing, you can provision these resources through a cloud provider.

**Example:**

Instead of purchasing a physical server, you can launch an AWS EC2 instance, install PHP and Nginx, and deploy your application.

## 2. Cloud Service Models

Cloud computing primarily provides three service models:

### The three cloud service models

#### IaaS – Infrastructure as a Service

Provides virtualized infrastructure such as computing, networking, and storage. You manage the operating system, runtime, application, and data.

![Infrastructure as a Service IaaS cloud architecture virtual machines networking storage diagram](images/iaas-architecture.png)

**Example:** AWS EC2.

#### PaaS – Platform as a Service

Provides managed infrastructure and an application platform. You focus primarily on your application code and data rather than managing servers and operating systems.

![Platform as a Service PaaS cloud application deployment architecture diagram](images/paas-architecture.png)

**Example:** AWS Elastic Beanstalk.

#### SaaS – Software as a Service

Provides a ready-to-use software application. The provider manages the underlying infrastructure, platform, and application.

![Software as a Service SaaS application users accessing cloud software diagram](images/saas-architecture.png)

**Examples:** Gmail, Microsoft 365, Salesforce.

### 2.1 IaaS – Infrastructure as a Service

IaaS provides virtualized computing infrastructure over the internet.

The provider manages the physical infrastructure, while you manage the operating system and software stack.

**What the provider manages:**
- Physical servers and hardware.
- Data centers.
- Physical networking.
- Virtualization infrastructure.

**What you manage:**
- Operating system.
- Runtime and dependencies.
- Application code.
- Application data.
- OS-level security and configuration.

**AWS example: EC2**

Suppose you launch an EC2 instance.

You are responsible for:
1. Selecting an operating system such as Ubuntu.
2. Installing PHP, Nginx, and Composer.
3. Configuring your application.
4. Managing firewall rules and server security.
5. Deploying application updates.
6. Monitoring server performance.

This provides flexibility but also requires infrastructure-management knowledge.

### 2.2 PaaS – Platform as a Service

PaaS provides a managed application platform.

You primarily focus on developing and deploying your application instead of managing the underlying server infrastructure.

**Provider manages:**
- Physical infrastructure.
- Virtualization.
- Operating system.
- Platform/runtime management, depending on the service.

**You manage:**
- Application code.
- Application configuration.
- Application data.
- Application-level security.

**AWS example: Elastic Beanstalk**

You upload your PHP or Node.js application, configure its environment, and Elastic Beanstalk handles much of the infrastructure provisioning, deployment, and application health management.

Note: You still have responsibilities for application security, configuration, data, and service-level decisions.

### 2.3 SaaS – Software as a Service

SaaS provides a complete, ready-to-use software application over the internet.

You don't need to install or maintain the underlying application infrastructure.

**Provider manages:**
- Infrastructure.
- Operating systems.
- Application runtime.
- Application software.
- Maintenance and updates.

**You manage:**
- Your account.
- Your application-specific configuration.
- Your data and access permissions, within the service's capabilities.

**Examples:**
- Gmail – Email service.
- Salesforce – CRM platform.
- Microsoft 365 – Productivity software.

You simply access the application through a browser or client application.

*Important correction:* SaaS does not necessarily mean you redirect users to another application. It means the software is already provided and operated as a service.

### 2.4 Comparison of IaaS, PaaS, and SaaS

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical hardware | Provider | Provider | Provider |
| Networking infrastructure | Provider | Provider | Provider |
| Operating system | You | Provider | Provider |
| Runtime | You | Provider | Provider |
| Application | You | You | Provider |
| Application data | You | You | You manage your data/access |
| Infrastructure maintenance | Shared | Mostly provider | Provider |

**Easy way to remember:**

- IaaS: Rent infrastructure.
- PaaS: Rent a development/deployment platform.
- SaaS: Use ready-made software.

---

## 3. Traditional Computing vs Cloud Computing

Before cloud computing became widely adopted, organizations generally purchased and maintained their own physical infrastructure.

This is commonly called on-premises or traditional computing.

![Traditional computing server room and modern cloud computing virtual infrastructure comparison](images/traditional-vs-cloud.png)

### 3.1 Traditional Computing Workflow

Suppose a company wants to launch a web application.

It needs to:

1. Purchase physical servers.
2. Arrange server racks and data center space.
3. Purchase networking equipment.
4. Configure firewalls and networking.
5. Install operating systems.
6. Configure databases and application servers.
7. Maintain hardware and replace failed components.
8. Plan for future capacity.

### 3.2 Cloud Computing Workflow

The same company can:

1. Create an AWS account.
2. Configure networking using VPC.
3. Launch EC2 instances.
4. Provision managed databases using RDS.
5. Configure S3 for file storage.
6. Configure security and access permissions.
7. Deploy its application.

Resources can be provisioned and modified through the AWS Console, CLI, APIs, or Infrastructure as Code.

### 3.3 Key Differences

| Factor | Traditional | Cloud |
|---|---|---|
| Hardware | Own hardware | Provider-owned |
| Initial investment | Usually high | Often lower |
| Maintenance | Your responsibility | Shared responsibility |
| Scalability | Requires capacity planning and hardware | Can provision resources on demand |
| Availability | Requires own redundancy | Multiple managed options |
| Payment | Hardware purchase and maintenance | Consumption or subscription-based |
| Provisioning | Often takes days/weeks | Can take minutes |
| Control | Greater physical control | Depends on service model |

### 3.4 Production Scenario: Application Traffic Growth

Imagine you operate a debt collection application.

Initially:
- 100 agents use the application.
- One application server is sufficient.
- Database load is relatively low.

After six months:
- 5,000 agents use the application.
- Concurrent requests increase.
- Database load increases.
- Response times become slower.

**Traditional approach:**

Purchase additional physical servers, configure them, connect networking, and deploy your application.

**Cloud approach:**

You can increase EC2 capacity, configure Auto Scaling, introduce a Load Balancer, and scale database resources as required.

This is one of the biggest advantages of cloud computing: elastic resource provisioning.

*Important:* Cloud is not automatically cheaper or infinitely scalable. Poor architecture and uncontrolled resource usage can increase costs significantly.

---

## 4. Cloud Deployment Models

Cloud deployment models describe how cloud infrastructure is owned, operated, and made available to users.

There are three commonly discussed models:

- Public Cloud
- Private Cloud
- Hybrid Cloud

### 4.1 Public Cloud

![Public cloud computing shared provider infrastructure multiple organizations diagram](images/public-cloud.png)

Public cloud infrastructure is operated by a third-party cloud provider and made available to multiple customers over the internet or private connections.

Examples:
- AWS
- Microsoft Azure
- Google Cloud Platform

**Example:** A startup hosts its complete application on AWS EC2, RDS, and S3.

### 4.2 Private Cloud

![Private cloud computing dedicated enterprise infrastructure architecture diagram](images/private-cloud.png)

Private cloud infrastructure is dedicated to a single organization.

It may be hosted in the organization's own data center or by a third-party provider.

**Example:** A bank operates a dedicated private cloud environment to maintain greater control over its infrastructure and security requirements.

### 4.3 Hybrid Cloud

![Hybrid cloud architecture on premises private cloud public cloud interconnected diagram](images/hybrid-cloud.png)

Hybrid cloud combines private infrastructure with public cloud infrastructure.

Both environments are connected so workloads and data can be integrated.

**Example:**

A financial organization maintains sensitive legacy systems in its own data center while hosting its customer-facing web application on AWS.

### 4.4 Comparison

| Factor | Public | Private | Hybrid |
|---|---|---|---|
| Infrastructure | Provider-owned | Dedicated | Combined |
| Resource sharing | Multiple customers | Single organization | Depends on environment |
| Control | Provider/service dependent | Greater control | Flexible |
| Initial investment | Usually lower | Usually higher | Varies |
| Scalability | High | Depends on capacity | Flexible |

**Interview point:** Public, private, and hybrid describe deployment models. IaaS, PaaS, and SaaS describe service models. They are two different classifications.

---

## 5. AWS Global Infrastructure

Now let's understand how AWS physically distributes its cloud infrastructure around the world.

AWS doesn't operate all its servers in one location. Its infrastructure is distributed geographically to improve availability, performance, and fault tolerance.

Three important concepts:

1. AWS Regions
2. Availability Zones
3. Edge Locations

![AWS global infrastructure Region Availability Zones and Edge Locations architecture diagram](images/aws-global-infrastructure.png)

### 5.1 AWS Region

An AWS Region is a separate geographical area where AWS operates its cloud infrastructure.

Each Region contains multiple Availability Zones.

Examples:

| Region | Region Code |
|---|---|
| US East (N. Virginia) | `us-east-1` |
| US West (Oregon) | `us-west-2` |
| Asia Pacific (Mumbai) | `ap-south-1` |
| Asia Pacific (Singapore) | `ap-southeast-1` |
| Asia Pacific (Hyderabad) | `ap-south-2` |

**Example:**

Suppose your application's primary users are located in India.

You may choose the Mumbai Region (`ap-south-1`) to reduce latency for many Indian users.

However, the best Region also depends on service availability, compliance, disaster recovery, and cost.

### 5.2 Availability Zone (AZ)

An Availability Zone is an isolated location within an AWS Region, consisting of one or more data centers with independent infrastructure.

A Region contains multiple Availability Zones.

**AWS Region – Mumbai (`ap-south-1`)**

| AZ 1 | AZ 2 | AZ 3 |
|---|---|---|
| Data centers | Data centers | Data centers |

*Conceptual illustration – not an exact physical AWS topology.*

**Important distinction:**

- Region = Geographical area.
- Availability Zone = Isolated infrastructure location inside a Region.
- Data Center = Physical facility containing computing infrastructure.

An Availability Zone may contain more than one data center. AWS also uses unique AZ identifiers per account, so AZ names such as `ap-south-1a` may map to different physical zones across accounts.

### 5.3 Why do we need Multiple Availability Zones?

Imagine your application is deployed in only one Availability Zone.

If that AZ experiences an infrastructure failure, your application may become unavailable.

To reduce this risk, deploy your application across multiple Availability Zones.

![AWS high availability multi Availability Zone architecture with Application Load Balancer EC2 and RDS](images/aws-multi-az-high-availability.png)

**Production architecture:**

- Application server 1 → Availability Zone A.
- Application server 2 → Availability Zone B.
- Application Load Balancer → Distributes traffic.
- RDS Multi-AZ → Provides database availability through a standby in another AZ.

If one AZ becomes unavailable, the architecture can continue operating using healthy resources in another AZ, subject to correct configuration and application design.

This concept is called **High Availability (HA)**.

### 5.4 Edge Locations

Edge Locations are AWS sites used to deliver content closer to end users.

They are commonly used by Amazon CloudFront, AWS's content delivery network (CDN).

**Example:**

Your application is hosted in Mumbai, but a user accesses your website from London.

Without caching, static assets may need to be fetched from your origin in Mumbai.

With CloudFront, cached content can be delivered from a nearby edge location in London.

Benefits:
- Reduced latency for cached content.
- Faster static content delivery.
- Reduced origin server load.
- Improved global content distribution.

**Remember:** Edge Locations are not the same as Availability Zones. They serve different infrastructure purposes.

---

## 6. Important Cloud Computing Characteristics

These are fundamental characteristics you should understand for interviews and architecture discussions.

| Characteristic | Meaning | Example |
|---|---|---|
| On-demand self-service | Provision resources whenever required | Launch EC2 |
| Broad network access | Access resources over networks | Access AWS Console |
| Resource pooling | Provider shares underlying infrastructure across customers | Multi-tenant cloud |
| Rapid elasticity | Increase or decrease resources quickly | Auto Scaling |
| Measured service | Usage can be monitored and billed | EC2 billing |

## 7. Production Architecture: Putting Everything Together

Let's connect the concepts to a real application.

Suppose you are deploying a PHP + MySQL debt collection application on AWS.

![AWS production web application architecture with Route 53 CloudFront Application Load Balancer EC2 multiple Availability Zones RDS S3 and VPC](images/aws-production-web-application-architecture.png)

A possible architecture:

1. Route 53 – Domain name resolution.
2. CloudFront – Content delivery.
3. Application Load Balancer – Distributes incoming traffic.
4. EC2 – Runs PHP application instances.
5. RDS – Managed MySQL database.
6. S3 – Stores documents and uploaded files.
7. VPC – Provides isolated networking.
8. IAM – Controls permissions.
9. CloudWatch – Monitors application infrastructure.

The infrastructure can be deployed across multiple Availability Zones in one AWS Region.

This is how cloud computing concepts translate into real production systems.

---

## 8. Important Terminology – Quick Revision

| Term | Meaning |
|---|---|
| Cloud Provider | Company providing cloud services |
| IaaS | Infrastructure as a Service |
| PaaS | Platform as a Service |
| SaaS | Software as a Service |
| On-Premises | Infrastructure hosted and managed in your own environment |
| Public Cloud | Cloud infrastructure offered to multiple customers |
| Private Cloud | Cloud infrastructure dedicated to one organization |
| Hybrid Cloud | Combination of private and public cloud |
| Region | Geographical AWS infrastructure area |
| Availability Zone | Isolated infrastructure location within a Region |
| Edge Location | Site used for low-latency content delivery |
| High Availability | Architecture designed to minimize downtime |
| Scalability | Ability to handle changing workloads |
| Elasticity | Ability to dynamically adjust resources |

## 9. Common Interview Questions

**Q1. What is cloud computing?**

Cloud computing is the on-demand delivery of computing resources such as servers, storage, databases, networking, and software over the internet.

**Q2. What is the difference between IaaS, PaaS, and SaaS?**

IaaS provides infrastructure, PaaS provides a managed application platform, and SaaS provides ready-to-use software.

**Q3. Is EC2 IaaS or PaaS?**

EC2 is primarily an IaaS service because users manage the operating system and application environment.

**Q4. What is the difference between Region and Availability Zone?**

A Region is a geographical area containing multiple Availability Zones. An Availability Zone is an isolated infrastructure location within a Region.

**Q5. Why should we deploy applications across multiple AZs?**

To improve availability and reduce the impact of an individual Availability Zone failure.

**Q6. Is AWS a public cloud?**

Yes. AWS primarily operates as a public cloud provider, although it also offers services and deployment options supporting private and hybrid environments.

**Q7. Is cloud computing always cheaper than traditional computing?**

No. Cloud computing reduces upfront infrastructure investment, but ongoing costs depend on resource usage, architecture, pricing, and operational efficiency.

---

## 10. Knowledge Check

Test your understanding before moving to the next lesson.

### Lesson 01 assessment

**1. You want to rent a virtual server and manage Ubuntu, PHP, Nginx, and your application yourself. Which model?**

- [ ] SaaS
- [ ] PaaS
- [x] IaaS
- [ ] Hybrid Cloud

**Explanation:** EC2 is an IaaS service. You manage the operating system and application stack.

**2. Which cloud model provides ready-to-use software?**

- [ ] IaaS
- [ ] PaaS
- [x] SaaS
- [ ] Private Cloud

**Explanation:** SaaS provides complete software applications, such as Gmail.

**3. What does an AWS Region represent?**

- [ ] A single server
- [x] A geographical area
- [ ] A virtual machine
- [ ] A database

**Explanation:** A Region is a geographical area containing multiple Availability Zones.

**4. What is the main purpose of deploying EC2 instances across multiple AZs?**

- [ ] Reduce coding complexity
- [x] Improve availability
- [ ] Avoid using IAM
- [ ] Eliminate all costs

**Explanation:** Multiple AZs help maintain service availability during infrastructure failures.

**5. Which AWS service primarily uses Edge Locations for content delivery?**

- [ ] RDS
- [ ] EC2
- [x] CloudFront
- [ ] IAM

**Explanation:** CloudFront uses edge locations to cache and deliver content closer to users.

---

## 11. Practical Exercises

Before moving forward, try these:

1. Explain IaaS, PaaS, and SaaS using your own PHP application as an example.
2. Explain why a company might choose AWS instead of maintaining its own data center.
3. Draw an architecture containing one AWS Region and two Availability Zones.
4. Explain what happens when one Availability Zone becomes unavailable.
5. Explain why CloudFront uses Edge Locations.

---

## Lesson 01 – Completion Summary

**Lesson content prepared**

You have covered:

- Cloud computing fundamentals.
- IaaS, PaaS, SaaS.
- Traditional vs cloud computing.
- Public, private, and hybrid cloud.
- AWS global infrastructure.
- Regions, Availability Zones, and Edge Locations.
- High availability and production architecture.
