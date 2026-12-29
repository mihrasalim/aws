# Types of Cloud Computing and Cloud Services

*Beginner-friendly teaching notes | DevOps students*

Cloud computing is mainly classified into two categories:

1. **Cloud Deployment Models** – Where and how the cloud infrastructure is deployed.
2. **Cloud Service Models** – What type of service the cloud provider offers to the customer.

This is an important AWS fundamentals topic.

---

## Part 1: Types of Cloud Computing (Deployment Models)

There are 4 commonly discussed deployment models:

1. Public Cloud
2. Private Cloud
3. Hybrid Cloud
4. Community Cloud

### 1. Public Cloud

**Definition:** A public cloud is a cloud infrastructure provided by a third-party cloud provider over the internet, where resources are offered to multiple customers.

**Examples:** AWS, Microsoft Azure, Google Cloud

**Real-life example:** Imagine a large apartment building.
- The building is owned by a company.
- Different families rent different apartments.
- Each family uses their own apartment.
- The building infrastructure is shared.

Similarly, AWS provides cloud infrastructure to different companies.

**Advantages**
- No need to purchase physical servers.
- Pay according to usage and pricing.
- Easy to scale.
- Globally accessible.

**Disadvantages**
- Internet connectivity is usually needed for remote access.
- Security and access controls must be configured properly.
- Usage costs can increase unexpectedly.

**AWS example:** A company launches an Ubuntu virtual server using AWS EC2.

### 2. Private Cloud

**Definition:** A private cloud is a cloud infrastructure dedicated to a single organization.

**Real-life example:** Imagine a company owns its own private house.
- Only that family uses the house.
- They have control over the infrastructure.
- They manage their own resources.

Similarly, a private cloud is dedicated to one organization.

**Technologies used**
- VMware
- OpenStack
- Microsoft Azure Stack

**Advantages**
- Greater control over infrastructure.
- Can meet specific security and compliance requirements.
- Customizable.

**Disadvantages**
- Expensive to build and maintain.
- Requires skilled administrators.
- Scaling may require additional infrastructure.

**Example:** A bank builds a private cloud to host certain internal applications and sensitive workloads.

> **Note:** A private cloud is not necessarily on-premises; it can also be hosted by a third party.

### 3. Hybrid Cloud

**Definition:** Hybrid cloud is a combination of private cloud and public cloud infrastructure connected so they can work together.

**Real-life example:** Imagine a company that:
- Stores sensitive customer information in its private cloud.
- Hosts its public website on AWS.
- Connects both environments securely.

**Advantages**
- Flexibility.
- Sensitive workloads can remain in private infrastructure.
- Public cloud resources can be used for scaling.

**Disadvantages**
- Networking is more complex.
- Management is more difficult.
- Security configuration across environments requires care.

**AWS example:** A company uses its on-premises data center together with AWS EC2 and AWS S3.

### 4. Community Cloud

**Definition:** A community cloud is infrastructure shared by multiple organizations that have common requirements, such as security, compliance, or mission.

**Real-life example:** Imagine several government departments sharing a cloud infrastructure.
- Department A uses it.
- Department B uses it.
- Department C uses it.

They share infrastructure designed for their common requirements.

**Advantages**
- Shared cost.
- Common security and compliance requirements.
- Collaboration between organizations.

**Disadvantages**
- Shared governance can be complicated.
- Less flexible than a cloud dedicated to one organization.

### Deployment Models Comparison

| Type | Who uses it? | Example |
|---|---|---|
| Public Cloud | Multiple customers | AWS |
| Private Cloud | One organization | Private OpenStack cloud |
| Hybrid Cloud | One organization using connected private and public clouds | Private DC + AWS |
| Community Cloud | Organizations with common needs | Shared government cloud |

---

## Part 2: Cloud Computing Service Models

There are 3 major cloud service models:

- **IaaS** – Infrastructure as a Service
- **PaaS** – Platform as a Service
- **SaaS** – Software as a Service

The easiest way to explain these to beginners is with a **pizza analogy**. Imagine you want to eat pizza.

### 1. IaaS – Infrastructure as a Service

**Definition:** IaaS provides virtualized computing infrastructure such as virtual machines, storage, and networking over the internet.

**Example:** AWS EC2

**What does AWS provide?**
- Virtual machine
- Virtual networking
- Virtual storage
- Physical server infrastructure

**What does the customer manage?**
- Operating system
- Software installation
- Application
- Data
- Many security configurations

**Real-life analogy: Making pizza at home.** You receive ingredients and prepare the pizza yourself. Similarly, AWS gives you a virtual server, and you configure it.

**AWS services under IaaS**
- Amazon EC2
- Amazon EBS
- Amazon VPC

**DevOps example:** A DevOps engineer launches an EC2 instance, installs Ubuntu, installs Jenkins, and configures a CI/CD pipeline.

### 2. PaaS – Platform as a Service

**Definition:** PaaS provides a platform for developers to build, deploy, and manage applications without managing the underlying infrastructure in full.

**What does the cloud provider manage?**
- Physical infrastructure
- Operating system
- Runtime platform
- Much of the server management

**What does the customer manage?**
- Application code
- Application configuration
- Data

**Real-life analogy: Pizza restaurant.** You give the restaurant your order. The restaurant prepares the pizza for you. You don't need to manage the kitchen equipment.

**AWS example: AWS Elastic Beanstalk.** You upload your application, and Elastic Beanstalk helps deploy it while managing much of the environment.

Other PaaS examples include Google App Engine and Heroku.

**DevOps example:** A developer uploads a Node.js application to Elastic Beanstalk without manually creating and configuring every server component.

### 3. SaaS – Software as a Service

**Definition:** SaaS provides ready-to-use software over the internet. Users access the application without installing or managing its underlying infrastructure.

**What does the provider manage?** Almost everything related to the service's infrastructure and application operations.

**What does the customer manage?**
- User account
- Data they enter
- User-level settings

**Real-life analogy: Ordering ready-made pizza.** You receive the pizza and eat it. You don't make it yourself.

**Examples**
- Gmail
- Google Docs
- Microsoft 365
- Salesforce

**DevOps connection:** Jira, GitHub, and other hosted software services can be used as SaaS products, allowing teams to collaborate without managing their own application servers.

---

## Part 3: IaaS vs PaaS vs SaaS

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Application | Customer | Customer | Provider |
| Data | Customer | Customer | Customer manages their data |
| Runtime | Customer | Provider | Provider |
| Operating System | Customer | Provider | Provider |
| Virtualization | Provider | Provider | Provider |
| Physical Server | Provider | Provider | Provider |

*Simplified responsibility model. Exact responsibilities depend on the service and configuration.*

### Easy way to remember

- **IaaS = Rent infrastructure** – You manage the OS and applications.
- **PaaS = Deploy applications** – The provider manages the platform.
- **SaaS = Use software** – The provider delivers ready-to-use software.
