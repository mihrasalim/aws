# AWS VPC: Security Groups vs Network ACLs & VPC Peering

*DevOps Training | Beginner-friendly explanation*

Today, we will learn three important AWS networking concepts:

1. Security Groups (Stateful)
2. Network ACLs (Stateless)
3. VPC Peering

---

## 1. What is a Security Group?

### Definition

A **Security Group** is a virtual firewall that controls inbound and outbound traffic for AWS resources such as EC2 instances.

Security Groups operate at the resource's **network interface level**.

### Why do we use Security Groups?

Suppose you launch an EC2 instance hosting a website. You want:

- Users to access the website through HTTP (port 80).
- Users to access the website through HTTPS (port 443).
- Only administrators to access SSH (port 22).
- Unauthorized traffic to be blocked.

You can configure these rules using a Security Group.

### Example: Security Group Rules

**Inbound Rules**

| Type  | Port | Source    | Purpose               |
|-------|------|-----------|-----------------------|
| SSH   | 22   | Your IP   | Linux administration  |
| HTTP  | 80   | 0.0.0.0/0 | Website access        |
| HTTPS | 443  | 0.0.0.0/0 | Secure website access |

**Outbound Rules**

| Type        | Port | Destination |
|-------------|------|-------------|
| All traffic | All  | 0.0.0.0/0   |

> The default outbound rule for a newly created Security Group typically allows all outbound IPv4 traffic. This can be modified.

---

## 2. What is Stateful?

### Stateful Firewall

A Security Group is **stateful**.

**Meaning:** If a connection is allowed in one direction, the response traffic for that connection is automatically allowed, regardless of outbound or inbound rules.

### Example

A user accesses your EC2 web server.

```
Client → EC2 Server
       HTTP Request (Port 80)

EC2 Server → Client
           HTTP Response
```

If the inbound rule allows port 80, the response traffic is automatically permitted by the Security Group. You do not need to create a separate rule for the response traffic.

### Simple example

Imagine a hotel receptionist. If a visitor is allowed to enter the hotel, the receptionist recognizes that visitor when they leave. This is the basic idea of stateful behavior.

---

## 3. What is a Network ACL (NACL)?

### Definition

A **Network Access Control List (NACL)** is a firewall that controls inbound and outbound traffic at the **subnet level**.

A NACL is associated with a subnet rather than an individual EC2 instance.

### Why do we use NACLs?

NACLs provide an additional layer of network security. For example, you may want to:

- Allow traffic from specific IP addresses.
- Block traffic from a particular IP address.
- Restrict certain ports.
- Apply rules to all resources inside a subnet.

### Example NACL Inbound Rules

| Rule Number | Type        | Port | Source          | Action |
|-------------|-------------|------|-----------------|--------|
| 100         | HTTP        | 80   | 0.0.0.0/0       | Allow  |
| 110         | SSH         | 22   | 192.168.1.0/24  | Allow  |
| 120         | All Traffic | All  | 203.0.113.10/32 | Deny   |
| *           | All Traffic | All  | All             | Deny   |

### Important NACL concept

- NACL rules are evaluated in **ascending order of rule number**.
- The **first matching rule** determines whether the traffic is allowed or denied.
- NACLs support both **Allow** and **Deny** rules.

---

## 4. What is Stateless?

### Stateless Firewall

A Network ACL is **stateless**.

**Meaning:** Inbound and outbound traffic are evaluated independently. Allowing a request inbound does not automatically allow the response outbound.

### Example

Suppose an EC2 web server receives an HTTP request from a client.

```
Client → EC2 Server
HTTP Request (Port 80)
```

NACL inbound rule:

| Rule | Port | Action |
|------|------|--------|
| 100  | 80   | Allow  |

Now the EC2 server sends a response.

```
EC2 Server → Client
HTTP Response
```

You must **also** configure the outbound NACL to allow the response traffic. For IPv4 HTTP clients, this typically involves allowing the relevant **ephemeral destination ports** (commonly 1024–65535).

### Why ephemeral ports?

When a client connects to a web server, the client typically uses a temporary port for receiving the response. For example:

```
Client IP:   192.168.1.10
Client Port: 50000

Server IP:   10.0.1.10
Server Port: 80
```

The response goes:

```
Server Port: 80
    ↓
Client Port: 50000
```

The NACL must permit this return traffic independently.

---

## 5. Security Groups vs Network ACLs

| Feature         | Security Group                                               | Network ACL                                       |
|-----------------|--------------------------------------------------------------|---------------------------------------------------|
| Firewall level  | Resource / Network Interface                                 | Subnet                                            |
| Type            | Stateful                                                     | Stateless                                         |
| Allow rules     | Yes                                                          | Yes                                               |
| Deny rules      | No explicit deny rules                                       | Yes                                               |
| Rule evaluation | All applicable rules                                         | Ordered by rule number                            |
| Return traffic  | Automatically allowed for tracked connections                | Must be explicitly allowed                        |
| Association     | EC2 or other supported resource                              | Subnet                                            |
| Default         | New SG denies inbound, allows outbound by default            | Default NACL allows all; custom NACL denies all   |

### Easy way to remember

- **Security Group = Stateful** — Allow the connection, and response traffic is automatically allowed.
- **Network ACL = Stateless** — Allow inbound and outbound traffic separately.

### Real-world example

Imagine an apartment building:

- **Security Group** = Security guard assigned to a particular apartment.
- **Network ACL** = Security checkpoint at the apartment building entrance.

Both provide security, but they operate at different levels.

---

## 6. What is VPC Peering?

### Definition

**VPC Peering** is a networking connection between two VPCs that allows resources in those VPCs to communicate using private IP addresses.

VPC Peering can connect:

- Two VPCs in the same AWS Region.
- Two VPCs in different AWS Regions.
- VPCs belonging to different AWS accounts, with appropriate permissions and setup.

### Simple explanation

Imagine two companies:

- Company A has its own private network.
- Company B has its own private network.

They want to communicate privately without sending traffic through the public Internet. VPC Peering creates a private network connection between the two VPCs.

---

## 7. VPC Peering Architecture

```mermaid
flowchart LR
    subgraph A["VPC A - 10.0.0.0/16"]
        EA["EC2 Instance A"] --- RA["Route Table A"]
    end
    subgraph B["VPC B - 10.1.0.0/16"]
        EB["EC2 Instance B"] --- RB["Route Table B"]
    end
    RA <-->|VPC Peering Connection| RB
```

### Example

**VPC A**
- CIDR: `10.0.0.0/16`
- EC2 IP: `10.0.1.10`

**VPC B**
- CIDR: `10.1.0.0/16`
- EC2 IP: `10.1.1.10`

The EC2 instance in VPC A needs to communicate with the EC2 instance in VPC B. You configure:

**Route Table A**

| Destination | Target                 |
|-------------|------------------------|
| 10.0.0.0/16 | local                  |
| 10.1.0.0/16 | VPC Peering Connection |

**Route Table B**

| Destination | Target                 |
|-------------|------------------------|
| 10.1.0.0/16 | local                  |
| 10.0.0.0/16 | VPC Peering Connection |

You must also configure Security Groups and NACLs to permit the required traffic.

---

## 8. Important VPC Peering Rules

- VPC CIDR ranges **must not overlap**.
- Peering connections are not automatically created; they must be **requested and accepted**.
- Route Tables must be updated on **both sides**.
- Security Groups must allow the communication.
- VPC Peering is **not transitive**.

### What is Transitive Peering?

Suppose you have three VPCs:

```mermaid
flowchart LR
    A["VPC A"] ---|Peering 1| B["VPC B"]
    B ---|Peering 2| C["VPC C"]
```

- VPC A can communicate with VPC B.
- VPC B can communicate with VPC C.
- But VPC A **cannot** automatically communicate with VPC C through VPC B.

This is called the **non-transitive** nature of VPC Peering.

---

## 9. VPC Peering Practical Steps

In the AWS Console:

1. Open the VPC Console.
2. Select **Peering Connections**.
3. Click **Create Peering Connection**.
4. Select the Requester VPC.
5. Select the Accepter VPC.
6. Create the peering connection.
7. Accept the request if required.
8. Update Route Tables in both VPCs.
9. Update Security Groups.
10. Test connectivity between EC2 instances.

For testing, you can use:

```bash
ping 10.1.1.10
```

Or test a specific port:

```bash
nc -zv 10.1.1.10 22
```

> **Note:** Ping requires ICMP permission, and port testing requires the target service to be running and network rules to permit it.

---

## 10. Quick Revision for Students

| Topic              | Key Point                                              |
|--------------------|--------------------------------------------------------|
| Security Group     | Stateful firewall at resource level                    |
| Network ACL        | Stateless firewall at subnet level                     |
| Stateful           | Return traffic automatically permitted for tracked connections |
| Stateless          | Return traffic must be permitted separately            |
| VPC Peering        | Private communication between two VPCs                 |
| CIDR Overlap       | Not allowed for VPC Peering                            |
| Transitive Peering | Not supported                                          |

---

## Interview Questions

1. What is a Security Group?
2. Why is a Security Group called Stateful?
3. What is a Network ACL?
4. Why is a Network ACL called Stateless?
5. What is the difference between Security Groups and NACLs?
6. Can a NACL block a specific IP address?
7. What is VPC Peering?
8. Can two VPCs with overlapping CIDRs be peered?
9. Is VPC Peering transitive?
10. Do we need to configure Route Tables for VPC Peering?

---

*The next topic in your AWS syllabus is EC2 Instance Types, AMIs, and Key Pairs.*
