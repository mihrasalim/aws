# AWS VPC, Subnets and Route Tables

## 1. What is a VPC?

A **VPC (Virtual Private Cloud)** is a logically isolated virtual network in AWS where you can launch and manage cloud resources.

Think of a VPC as your own private network inside AWS.

Within a VPC, you can:

- Create subnets
- Assign IP address ranges
- Configure route tables
- Control network traffic
- Launch EC2 instances and databases
- Connect to the Internet

### Example

Suppose you are building an e-commerce application. You create a VPC with this CIDR:

```
10.0.0.0/16
```

Inside that VPC, you create:

| Subnet         | CIDR        | Purpose            |
| -------------- | ----------- | ------------------ |
| Public Subnet  | 10.0.1.0/24 | Web Server         |
| Private Subnet | 10.0.2.0/24 | Application Server |
| Private Subnet | 10.0.3.0/24 | Database Server    |

---

## 2. What is a Subnet?

A **Subnet** is a smaller network created inside a VPC using a portion of the VPC's IP address range.

A subnet helps you organize and isolate resources within your VPC.

AWS provides two common subnet configurations:

- Public Subnet
- Private Subnet

---

## 3. What is a Public Subnet?

A **Public Subnet** is a subnet whose associated Route Table contains a route to an **Internet Gateway (IGW)**.

A resource in a Public Subnet can communicate with the Internet if the required networking and security configuration is in place.

### Requirements for Internet access

1. The VPC must have an Internet Gateway attached.
2. The subnet's Route Table must have a route to the Internet Gateway.
3. The EC2 instance must have a Public IPv4 address or Elastic IP for direct IPv4 Internet communication.
4. Security Group and Network ACL rules must allow the traffic.

### What do we deploy in a Public Subnet?

- Web Servers
- Bastion Hosts
- Public-facing Load Balancers

### Example

A website that customers access through the Internet can use a Web Server in a Public Subnet.

---

## 4. What is a Private Subnet?

A **Private Subnet** is a subnet that does not have a direct route to an Internet Gateway for Internet access.

Resources in a Private Subnet are not directly reachable from the Internet by default.

### What do we deploy in a Private Subnet?

- Database Servers
- Application Servers
- Internal APIs
- Backend Services

### Example

In an e-commerce application:

- Web Server → Public Subnet
- Application Server → Private Subnet
- Database Server → Private Subnet

The database should not be directly exposed to the Internet.

### Can a Private Subnet access the Internet?

Yes. A Private Subnet can access the Internet for outbound connections through a **NAT Gateway**.

For example, a private EC2 instance may need to download software updates.

The NAT Gateway allows outbound connections while preventing unsolicited inbound Internet connections to the private instance.

---

## 5. Difference Between Public and Private Subnets

| Feature                  | Public Subnet                             | Private Subnet                    |
| ------------------------ | ----------------------------------------- | --------------------------------- |
| Internet Gateway route   | Yes                                       | No direct IGW route               |
| Public IP                | Often required for direct Internet access | Usually not assigned              |
| Internet inbound access  | Possible with proper configuration        | Not directly available            |
| Internet outbound access | Through IGW                               | Through NAT Gateway, if configured |
| Typical resources        | Web Server, Bastion Host                  | Database, Application Server      |
| Security                 | Internet-facing                           | Internal network                  |

---

## 6. What is a Route Table?

A **Route Table** is a collection of routing rules that determines where network traffic should go.

Each route contains two important fields:

- **Destination**: Where the traffic is going
- **Target**: Where the traffic should be sent

Think of a Route Table as a GPS navigation system for network traffic.

### Example: Public Route Table

| Destination | Target     |
| ----------- | ---------- |
| 10.0.0.0/16 | local      |
| 0.0.0.0/0   | igw-123456 |

Explanation:

- `10.0.0.0/16` → Traffic within the VPC
- `0.0.0.0/0` → Any IPv4 destination not matched by a more specific route
- `igw-123456` → Send the traffic to the Internet Gateway

### Example: Private Route Table

| Destination | Target     |
| ----------- | ---------- |
| 10.0.0.0/16 | local      |
| 0.0.0.0/0   | nat-123456 |

Explanation:

- VPC internal traffic uses the `local` route.
- Internet-bound traffic goes through the NAT Gateway.

> A private subnet's Route Table does not need a default route to a NAT Gateway if Internet access is not required.

---

## 7. Complete AWS VPC Architecture

```mermaid
flowchart TD
    Users([Internet Users]) --> IGW[Internet Gateway]
    IGW --> Public

    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph Public["Public Subnet"]
            Web[Web Server EC2]
            NAT[NAT Gateway]
        end
        subgraph Private["Private Subnet"]
            App[Application Server]
        end
        subgraph PrivateDB["Private Database Subnet"]
            DB[(RDS Database)]
        end
        Web --> App
        App --> DB
        App -. outbound .-> NAT
    end

    NAT -.-> IGW
```

### Traffic flow

**Inbound traffic:**

```
Internet User → Internet Gateway → Public Subnet → Web Server → Application Server → Database
```

**Outbound traffic from a private server:**

```
Private EC2 → NAT Gateway → Internet Gateway → Internet
```

The database is not directly accessible from the Internet.

---

## 8. Classroom Summary

| Concept         | Simple Definition                                                        |
| --------------- | ------------------------------------------------------------------------ |
| VPC             | Your own virtual network in AWS                                          |
| Subnet          | A smaller network inside a VPC                                           |
| Public Subnet   | A subnet with a route to an Internet Gateway                             |
| Private Subnet  | A subnet without a direct route to an Internet Gateway                   |
| Route Table     | Rules that determine where network traffic goes                          |
| Internet Gateway | Enables Internet connectivity for resources with appropriate configuration |
| NAT Gateway     | Allows private resources to initiate outbound Internet connections       |
