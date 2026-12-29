# Cloud Computing – Beginner Notes

## 1. What is Cloud Computing?

**Simple definition:** Cloud computing is the delivery of computing services such as servers, storage, databases, networking, and software over the internet.

Instead of buying and maintaining our own physical computers or servers, we can use computing resources provided by cloud service providers.

**Examples of cloud providers:**
- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)

**Explain it in a simple way:** Imagine you want to watch a movie. You have two options:
- Buy a DVD player and DVDs.
- Use Netflix through the internet.

Cloud computing is similar. Instead of owning all the computing infrastructure, you use resources over the internet.

---

## 2. Why do we need cloud computing?

Imagine a company wants to host its website.

**Traditional method (On-Premises)** – the company must:
- Purchase physical servers.
- Buy networking equipment.
- Arrange electricity and cooling.
- Maintain hardware.
- Hire administrators.
- Upgrade hardware when required.

This requires a large initial investment.

**Cloud computing method** – the company can:
- Rent virtual servers.
- Store files in cloud storage.
- Use managed databases.
- Scale resources when required.
- Pay according to usage and pricing model.

> **Main idea:** Cloud computing reduces the need to own and maintain all physical infrastructure.

---

## 3. Real-life examples of cloud computing

| Service | What it does |
|---|---|
| Google Drive | Store files online |
| Netflix | Stream movies over the internet |
| Gmail | Use email without maintaining your own mail server |
| AWS | Rent servers, storage, networking, and more |

---

## 4. Types of Cloud Computing

There are three main cloud deployment models.

| Type | Explanation | Example |
|---|---|---|
| Public Cloud | Cloud resources provided to customers over the internet | AWS, Azure |
| Private Cloud | Cloud infrastructure dedicated to one organization | Private company cloud |
| Hybrid Cloud | Combination of public and private cloud | Company uses private data center and AWS |

**Simple example:**
- Public cloud: Renting an apartment in a large building.
- Private cloud: Owning a private house.
- Hybrid cloud: Owning a house and renting another apartment when needed.

---

## 5. Cloud Service Models

Cloud computing has three major service models.

| Model | Full form | Example |
|---|---|---|
| IaaS | Infrastructure as a Service | AWS EC2 |
| PaaS | Platform as a Service | AWS Elastic Beanstalk |
| SaaS | Software as a Service | Gmail |

### IaaS – Infrastructure as a Service
The cloud provider gives you virtual infrastructure. You manage:
- Operating system
- Applications
- Data

Example: AWS EC2.

### PaaS – Platform as a Service
The provider manages more of the infrastructure and platform, allowing you to focus on deploying your application.

Example: AWS Elastic Beanstalk.

### SaaS – Software as a Service
You directly use software over the internet.

Examples:
- Gmail
- Google Docs
- Microsoft 365

---

## 6. Advantages of Cloud Computing

- **Cost Efficiency** – Reduces upfront hardware investment. Usage charges still apply.
- **Scalability** – Increase or decrease computing resources as demand changes.
- **Global Accessibility** – Access services from different locations through the internet.
- **On-Demand Resources** – Provision servers and other resources when needed.
- **Reliability** – Cloud services offer features for backup, availability, and recovery.

---

## 7. Cloud Computing Architecture – Basic Diagram

```mermaid
flowchart LR
    A[User / Client] --> B[Internet]
    B --> C[Cloud Provider]
    C --> D[Compute - Virtual Servers]
    C --> E[Storage - Files]
    C --> F[Database]
    C --> G[Networking]
```

**Explanation:**
- **User:** Person accessing the application.
- **Internet:** Connects the user to the cloud.
- **Compute:** Runs applications.
- **Storage:** Stores files.
- **Database:** Stores structured data.
- **Networking:** Connects cloud resources.

---

## 8. Cloud Computing vs Traditional Computing

| Traditional Computing | Cloud Computing |
|---|---|
| Buy physical server | Rent cloud server |
| Large upfront cost | Lower upfront cost |
| Hardware maintenance | Provider maintains underlying hardware |
| Manual hardware upgrades | Resources can be scaled |
| Usually tied to physical location | Resources accessible over networks |
