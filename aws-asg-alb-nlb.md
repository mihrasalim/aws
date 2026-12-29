# AWS Auto Scaling Groups & Load Balancers

**ALB (Layer 7) vs NLB (Layer 4)** — important AWS topics for DevOps engineers.

---

## 1. Auto Scaling Groups (ASG)

### Definition

An **Auto Scaling Group (ASG)** is an AWS service that automatically increases or decreases the number of EC2 instances based on demand or predefined conditions.

### Why do we need Auto Scaling?

Imagine you are hosting an e-commerce website:

- Normal traffic: 1,000 users
- During a sale: 10,000 users
- After the sale: traffic decreases

With only one EC2 instance, it may become overloaded during the sale. ASG automatically launches additional EC2 instances when traffic increases and terminates unnecessary instances when traffic decreases.

### Important ASG components

| Component | Explanation |
|---|---|
| Minimum capacity | Minimum number of EC2 instances |
| Desired capacity | Number of instances ASG tries to maintain |
| Maximum capacity | Maximum number of EC2 instances |
| Launch Template | Configuration used to launch EC2 instances |
| Scaling Policy | Rules that control scaling |
| Health Check | Identifies unhealthy EC2 instances |

### Example ASG configuration

| Setting | Example |
|---|---|
| Min capacity | 2 |
| Desired | 3 |
| Max capacity | 6 |

ASG maintains 3 instances initially, can scale down to 2, and can scale up to 6.

### How Auto Scaling works

Example scaling policy:

- CPU utilization above 70% → launch another EC2 instance
- CPU utilization below 30% → reduce EC2 instance count
- If an EC2 instance becomes unhealthy → ASG replaces it

> **Note:** These thresholds are example policies, not mandatory AWS defaults.

### Types of scaling

| Type | Description |
|---|---|
| Dynamic Scaling | Scales based on CloudWatch metrics or policies |
| Scheduled Scaling | Scales at a predefined time |
| Predictive Scaling | Uses historical patterns to forecast demand |
| Manual Scaling | Administrator changes capacity |

---

## 2. AWS Load Balancer

### Definition

A **Load Balancer** distributes incoming network traffic across multiple targets such as EC2 instances.

### Why do we need a Load Balancer?

Suppose 5,000 users access your website.

**Without a Load Balancer:**

- All requests may go to a single EC2 instance
- That instance may become overloaded
- The website may become slow or unavailable

**With a Load Balancer:**

- Requests are distributed across multiple EC2 instances
- It improves availability
- It reduces the load on individual servers
- It performs health checks on targets

AWS provides different types of Load Balancers. The two important ones are **ALB** and **NLB**.

---

## 3. ALB — Application Load Balancer (Layer 7)

### Layer 7 — Application Layer

ALB operates at the Application Layer of the OSI model. It understands HTTP and HTTPS traffic, including:

- URL paths
- Hostnames
- HTTP headers
- Query strings
- HTTP methods

### Example: Path-based routing

Imagine an application with three services:

- `/api` → Backend API
- `/admin` → Admin application
- `/shop` → Shopping application

ALB can route traffic based on the URL path.

```mermaid
flowchart TD
    U["Users"] --> ALB["Application Load Balancer"]
    ALB -->|"/api"| API["API EC2"]
    ALB -->|"/admin"| ADM["Admin EC2"]
    ALB -->|"/shop"| SHOP["Shop EC2"]
```

### ALB routing examples

| Incoming request | Target |
|---|---|
| example.com/api | API server |
| example.com/admin | Admin server |
| example.com/shop | Shop server |
| api.example.com | API server |

### ALB supports

- HTTP and HTTPS
- Host-based routing
- Path-based routing
- WebSocket
- SSL/TLS termination
- Redirects and fixed responses

### Real-world use cases

- Web applications
- E-commerce websites
- Microservices architecture
- Kubernetes applications using AWS Load Balancer Controller
- Websites that need HTTP/HTTPS routing

---

## 4. NLB — Network Load Balancer (Layer 4)

### Layer 4 — Transport Layer

NLB operates at the Transport Layer of the OSI model. It handles traffic using network connection information such as:

- TCP
- UDP
- TCP/UDP
- TLS listeners

NLB does **not** inspect HTTP URL paths such as `/api` or `/admin` for routing.

### Example

Imagine three EC2 instances running a TCP application on port 9000. The NLB distributes incoming connections among those instances.

```mermaid
flowchart TD
    C["Clients"] --> NLB["Network Load Balancer"]
    NLB -->|"TCP :9000"| E1["EC2 Instance 1"]
    NLB -->|"TCP :9000"| E2["EC2 Instance 2"]
    NLB -->|"TCP :9000"| E3["EC2 Instance 3"]
```

### NLB features

- Supports TCP, UDP, and TLS listeners
- Handles very high traffic volumes
- Provides ultra-low latency
- Can use static IP addresses per Availability Zone
- Supports Elastic IP addresses
- Preserves the client source IP in common configurations

### Real-world use cases

- Gaming servers
- TCP/UDP applications
- High-performance networking
- Real-time communication
- Applications requiring static IP addresses

---

## 5. ALB vs NLB — Main Differences

| Feature | ALB | NLB |
|---|---|---|
| Full form | Application Load Balancer | Network Load Balancer |
| OSI Layer | Layer 7 | Layer 4 |
| Layer name | Application | Transport |
| Protocols | HTTP, HTTPS | TCP, UDP, TLS |
| Routing | URL path, hostname, headers | IP and port based |
| Performance | High | Very high, ultra-low latency |
| Static IP | Not native per AZ | Yes |
| SSL termination | Yes | Yes (TLS listener) |
| Web applications | Best suited | Possible |
| Microservices | Excellent for HTTP routing | Suitable for network-level routing |
| Client IP preservation | Via headers such as `X-Forwarded-For` | Supported natively in common configurations |

> **Interview tip:** ALB understands application requests. NLB handles network connections.

---

## 6. How ASG and Load Balancer work together

This is one of the most important DevOps architecture concepts.

```mermaid
flowchart TD
    U["Users"] --> ALB["Application Load Balancer"]
    ALB --> TG["Target Group"]
    TG --> E1["EC2 Instance 1"]
    TG --> E2["EC2 Instance 2"]
    TG --> E3["EC2 Instance 3"]
```

The ASG registers the instances it launches into the Load Balancer's Target Group and deregisters those it terminates. The Load Balancer spreads traffic and runs health checks, while the ASG keeps the right number of healthy instances running.
