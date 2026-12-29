# AWS Auto Scaling Groups (ASG) & Load Balancers

*Complete beginner-friendly explanation for DevOps students*

In AWS, **Auto Scaling Groups (ASG)** and **Load Balancers** work together to maintain application availability, handle traffic, and manage EC2 instances automatically.

Let's understand each concept with real-world examples.

---

## 1. Auto Scaling Groups (ASG)

### What is an Auto Scaling Group?

An Auto Scaling Group is an AWS service that automatically increases or decreases the number of EC2 instances based on demand.

### Real-world example

Imagine you are running an online shopping website.

- **Normal traffic:** 1,000 users
- **During a festival sale:** 50,000 users
- **After the sale:** traffic returns to normal

If you manually create EC2 instances, it takes time and effort.

With ASG, AWS automatically launches or terminates EC2 instances according to the configured scaling policies.

### How ASG works

```mermaid
flowchart TD
    A[Website Traffic] --> B[ASG Scaling Policy]
    B -->|High CPU / Traffic| C[Launch New EC2 Instances]
    B -->|Low CPU / Traffic| D[Terminate Extra EC2 Instances]
    C --> E[Maintain Application Capacity]
    D --> E
```

### Important ASG parameters

| Parameter | Meaning |
|---|---|
| Minimum capacity | Lowest number of EC2 instances allowed |
| Desired capacity | Number of instances ASG tries to maintain |
| Maximum capacity | Highest number of EC2 instances allowed |

### Example configuration

| Setting | Value |
|---|---|
| Minimum capacity | 2 EC2 |
| Desired capacity | 2 EC2 |
| Maximum capacity | 5 EC2 |

ASG will maintain at least 2 instances and can scale up to 5 instances.

### Scaling example

**Normal traffic** — 2 instances running

```
EC2 1   EC2 2
```

**High traffic — Scale Out** — 5 instances running

```
EC2 1   EC2 2   EC2 3   EC2 4   EC2 5
```

**Traffic decreases — Scale In** — returns to 2 instances

```
EC2 1   EC2 2
```

- **Scale Out** = Increase the number of EC2 instances.
- **Scale In** = Decrease the number of EC2 instances.
- ASG also replaces unhealthy instances automatically when health checks indicate they need replacement.

---

## 2. What is a Load Balancer?

A Load Balancer distributes incoming application traffic across multiple EC2 instances.

### Real-world example

Imagine a restaurant with 3 counters.

- Counter 1 handles some customers.
- Counter 2 handles some customers.
- Counter 3 handles some customers.

If all customers go to one counter, it becomes overloaded. A Load Balancer distributes customers across all counters.

In AWS, the Load Balancer distributes requests across EC2 instances.

### AWS Load Balancer types

AWS provides different types of Load Balancers. Two important ones are:

- **ALB** — Application Load Balancer (Layer 7)
- **NLB** — Network Load Balancer (Layer 4)

---

## 3. ALB — Application Load Balancer (Layer 7)

### Layer 7 — Application Layer

ALB operates at the Application Layer of the OSI model. It understands HTTP and HTTPS traffic.

ALB can route traffic based on:

- URL path
- Hostname
- HTTP headers
- Query strings
- HTTP methods

### Example: E-commerce website

Suppose you have an e-commerce website with different microservices.

| URL | Target EC2 / Service |
|---|---|
| `shop.example.com/` | Frontend |
| `shop.example.com/products` | Product service |
| `shop.example.com/orders` | Order service |
| `shop.example.com/payment` | Payment service |

ALB can route requests based on URL path.

```mermaid
flowchart LR
    U[Users / Browser] --> ALB[ALB - Layer 7]
    ALB -->|/products| P[Product EC2 Group]
    ALB -->|/orders| O[Order EC2 Group]
    ALB -->|/payment| Pay[Payment EC2 Group]
```

### ALB features

- HTTP and HTTPS traffic
- Path-based routing
- Host-based routing
- SSL/TLS termination
- Integration with Auto Scaling Groups
- WebSocket support
- AWS WAF integration

### When to use ALB?

Use ALB when:

- Hosting websites
- Hosting web applications
- Running microservices
- Routing traffic based on URL paths
- Using HTTP or HTTPS

---

## 4. NLB — Network Load Balancer (Layer 4)

### Layer 4 — Transport Layer

NLB operates at the Transport Layer of the OSI model. It works with TCP, UDP, and TLS listener configurations.

NLB distributes traffic based on network information such as:

- IP address
- Port number
- TCP/UDP connection

Unlike ALB, NLB does **not** inspect HTTP URL paths for routing.

### Example

Suppose you have three backend servers running a TCP application on port 3306. NLB can distribute TCP connections among those servers.

```mermaid
flowchart LR
    C[Clients] --> NLB[NLB - Layer 4]
    NLB --> S1[EC2 Server 1]
    NLB --> S2[EC2 Server 2]
    NLB --> S3[EC2 Server 3]
```

### NLB features

- Very high performance and low latency
- TCP, UDP, and TLS traffic support
- Static IP addresses per Availability Zone
- Can use Elastic IP addresses
- Handles millions of connections
- Supports preservation of client source IP in common configurations

### When to use NLB?

Use NLB when:

- Handling high-volume TCP/UDP traffic
- Running gaming servers
- Running real-time applications
- Supporting applications that need static IP addresses
- Load balancing non-HTTP protocols

---

## 5. ALB vs NLB — Important Interview Question

| Feature | ALB | NLB |
|---|---|---|
| Full form | Application Load Balancer | Network Load Balancer |
| OSI Layer | Layer 7 | Layer 4 |
| Traffic | HTTP, HTTPS | TCP, UDP, TLS |
| Routing | Path, hostname, headers | IP and port based |
| Performance | Application-aware | Very high performance, low latency |
| Static IP | Not by default | Yes |
| Use case | Web applications | TCP/UDP applications |
| Microservices routing | Excellent | Limited |
| SSL termination | Yes | Yes, with TLS listeners |
| WAF integration | Yes | No direct ALB-style integration |

> **Note:** TLS can be configured on both ALB and NLB. NLB supports TLS listeners, while ALB supports HTTP/HTTPS application-level routing.

---

## 6. Complete AWS Architecture — ASG + ALB

This is a common architecture used in production environments.

```mermaid
flowchart TD
    U[Internet Users] --> IGW[Internet Gateway]
    IGW --> ALB[Application Load Balancer]
    ALB --> ASG[Auto Scaling Group]
    ASG --> E1[EC2 Instance 1 - AZ A]
    ASG --> E2[EC2 Instance 2 - AZ B]
    ASG --> E3[EC2 Instance 3 - AZ A]
    CW[CloudWatch Metrics] -.-> ASG
```

### Architecture explanation

1. Users access the website through the Internet.
2. Internet Gateway allows internet connectivity to the public-facing ALB.
3. ALB receives HTTP/HTTPS requests.
4. ALB distributes requests across EC2 instances.
5. ASG monitors capacity and scaling policies.
6. If CPU utilization increases, ASG launches more EC2 instances.
7. If an EC2 instance becomes unhealthy, ASG can replace it.
8. CloudWatch provides metrics for scaling decisions.

### Security best practice

- **ALB Security Group:** Allow HTTP/HTTPS from the internet as required.
- **EC2 Security Group:** Allow application traffic only from the ALB Security Group.
- **Database Security Group:** Allow database traffic only from the application tier.
- Place the database in **private subnets**.
- Use **multiple Availability Zones** for high availability.
