# AWS VPC: Internet Gateway (IGW) & NAT Gateway

*AWS Networking • Beginner-Friendly Class Notes*

In AWS VPC, an Internet Gateway (IGW) and NAT Gateway are used to provide internet connectivity to resources inside a VPC.

**The main difference:**

- **Internet Gateway (IGW):** Allows resources in a public subnet to communicate with the internet.
- **NAT Gateway:** Allows resources in a private subnet to access the internet without allowing unsolicited internet connections directly to those resources.

---

## 1. Internet Gateway (IGW)

### What is an Internet Gateway?

An Internet Gateway is a horizontally scaled, redundant, and highly available AWS component that enables communication between a VPC and the internet.

### Real-world example

Imagine a company has a web server hosted on an EC2 instance.

- Customers access the website from the internet.
- The web server receives requests from users.
- The web server sends responses back to users.

An Internet Gateway enables this internet connectivity.

### How IGW works

```mermaid
flowchart LR
    A[Internet User] <--> B[Internet]
    B <--> C[Internet Gateway - IGW]
    C <--> D

    subgraph VPC
        subgraph PS[Public Subnet]
            D[EC2 Web Server]
        end
    end
```

### Requirements for an EC2 instance to access the internet through IGW

1. VPC must have an Internet Gateway attached.
2. EC2 must be in a public subnet.
3. Route table must contain a route to the IGW.
4. EC2 must have a public IPv4 address or Elastic IP.
5. Security Group and Network ACL must permit the traffic.

### Public subnet route table

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | igw-xxxxxxxx |

> `0.0.0.0/0` means all IPv4 destinations outside the VPC's local CIDR.

---

## 2. NAT Gateway

### What is a NAT Gateway?

NAT stands for **Network Address Translation**.

A NAT Gateway allows instances in a private subnet to initiate connections to the internet while preventing the internet from initiating connections directly to those instances.

### Real-world example

Imagine a company database server running in a private subnet.

The database server needs to:

- Download software updates.
- Install security patches.
- Access external APIs.

But the company does not want the database server to be directly accessible from the internet.

A NAT Gateway solves this problem.

### How NAT Gateway works

```mermaid
flowchart LR
    A[Private EC2] --> B[NAT Gateway]
    B --> C[Internet Gateway]
    C --> D[Internet]

    subgraph PRIV[Private Subnet]
        A
    end
```

**Example:**

- Private EC2: `10.0.2.10`
- NAT Gateway public IP: `54.x.x.x`
- Internet destination: `8.8.8.8`

The private instance sends its traffic through the NAT Gateway. The NAT Gateway uses its public IP for internet communication. Response traffic returns through the NAT Gateway to the private instance.

---

## 3. IGW vs NAT Gateway

| Feature | Internet Gateway | NAT Gateway |
|---|---|---|
| Purpose | Direct internet connectivity | Outbound internet connectivity |
| Used by | Public subnet | Private subnet |
| Public IP required on EC2 | Yes, for IPv4 internet access | No |
| Inbound internet connection | Can be allowed | Not allowed unsolicited |
| Outbound internet | Yes | Yes |
| Location | Attached to VPC | Created inside public subnet (for public NAT) |
| Cost | No hourly IGW charge | Hourly and data processing charges |

*Reference: AWS documentation.*

---

## 4. Complete AWS VPC Architecture

```mermaid
flowchart TB
    I[Internet] <--> IGW[Internet Gateway]

    subgraph VPC["VPC: 10.0.0.0/16"]
        subgraph PUB["Public Subnet: 10.0.1.0/24"]
            WEB[EC2 Web Server]
            NAT["NAT Gateway + Elastic IP"]
        end
        subgraph APP["Private Subnet: 10.0.2.0/24"]
            APPSRV[EC2 Application Server]
        end
        subgraph DB["Private Database Subnet: 10.0.3.0/24"]
            RDS[(RDS Database)]
        end
    end

    IGW <--> WEB
    IGW <--> NAT
    APPSRV --> NAT
    WEB --> APPSRV
    APPSRV --> RDS
```

### Route table configuration

| Subnet | Destination | Target |
|---|---|---|
| Public | 10.0.0.0/16 | local |
| Public | 0.0.0.0/0 | IGW |
| Private App | 10.0.0.0/16 | local |
| Private App | 0.0.0.0/0 | NAT Gateway |
| Private DB | 10.0.0.0/16 | local |

> **Note:** The database subnet normally does not need a NAT route if the database doesn't require outbound internet access.

---

## Quick Revision Points

- The NAT Gateway must live in a **public** subnet; otherwise it has no path to the IGW.
- A NAT Gateway still depends on the IGW to actually reach the internet.
- A public IP alone isn't enough: without a route to the IGW, the instance still can't reach the internet.
- For high availability, deploy one NAT Gateway per Availability Zone.
