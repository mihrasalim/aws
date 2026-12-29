# AWS VPC, Subnets and Route Tables

Explaining these topics to students using a simple real-world example, diagrams, and AWS concepts.

---

## 1. What is a VPC?

A **VPC (Virtual Private Cloud)** is a private network inside AWS where we can launch and manage cloud resources such as:

- EC2 instances
- RDS databases
- Load balancers
- Subnets
- Security groups

### Real-world example

Imagine AWS is a large city.

| AWS Concept | Real-world analogy |
|---|---|
| AWS Cloud | City |
| VPC | Your private apartment compound |
| Subnets | Different sections inside your compound |
| EC2 instances | Computers inside the sections |
| Route Tables | Road direction boards |
| Internet Gateway | Main gate connecting your compound to the outside world |

### Why do we need a VPC?

Suppose a company is creating an e-commerce website. It needs:

- A web server to display the website.
- An application server to process customer requests.
- A database server to store customer details.

The company should not expose all servers to the internet. So, we create a VPC and divide it into public and private subnets.

---

## 2. What is a Subnet?

A **Subnet** is a smaller network inside a VPC. A VPC can be divided into multiple subnets to organize resources.

For example:

```
VPC — 10.0.0.0/16
│
├── Public Subnet   10.0.1.0/24  →  Web Server
│
└── Private Subnet  10.0.2.0/24  →  Database Server
```

There are two important types of subnets: public and private.

---

## 3. Public Subnet

A **Public Subnet** is a subnet whose route table contains a route to an Internet Gateway.

### Example

Imagine a shopping mall. The mall entrance is open to the public. Customers can enter from the road. Similarly, a public subnet can contain resources that need to be reachable from the internet.

### Common resources

- Web servers
- Bastion hosts
- Public-facing Load Balancers
- NAT Gateways

### How does a public EC2 instance access the internet?

For an EC2 instance to communicate directly with the internet, it generally needs:

1. A public subnet with a route to an Internet Gateway.
2. A public IPv4 address or Elastic IP.
3. Security Group rules allowing the required traffic.
4. Network ACL rules allowing the traffic.

> **Important:** A public subnet alone does not automatically make every EC2 instance publicly accessible.

### Example

```
Internet
   |
Internet Gateway (IGW)
   |
Public Subnet (10.0.1.0/24)
   |
EC2 Web Server
Public IP: 13.x.x.x
```

---

## 4. Private Subnet

A **Private Subnet** is a subnet that does not have a direct route to an Internet Gateway. It is used to keep backend resources away from direct internet access.

### Real-world example

Think about a bank.

- Customers can enter the reception area.
- The bank's server room is restricted.
- Customers cannot directly enter the server room.

Similarly, a private subnet is used for resources that should not be directly reachable from the internet.

### Common resources

- Database servers (MySQL, PostgreSQL)
- Application servers
- Internal backend services
- Private EC2 instances

### Example architecture

```
            INTERNET
               |
        Internet Gateway
               |
         PUBLIC SUBNET
          10.0.1.0/24
               |
         EC2 Web Server
               |
         PRIVATE SUBNET
          10.0.2.0/24
               |
          EC2 Database
          MySQL Server
```

In this architecture:

- Users access the web server.
- The web server communicates with the database.
- Users cannot directly access the database from the internet.

> **Note:** A private subnet can have outbound internet access through a NAT Gateway, if configured. It still does not provide direct inbound internet access to its instances.

---

## 5. Public Subnet vs Private Subnet

| Feature | Public Subnet | Private Subnet |
|---|---|---|
| Internet Gateway route | Yes | No direct route |
| Direct internet access | Possible with public IP and rules | Not directly |
| Public IP | Can be assigned | Usually not assigned |
| Web server | Common | Possible |
| Database server | Avoid for typical designs | Common |
| Security | Internet-facing | More isolated |

---

## 6. What is a Route Table?

A **Route Table** is a set of rules that determines where network traffic should go.

### Explain it to students like this

Imagine you are travelling from Kochi to Kozhikode. You see road direction boards:

- Kozhikode → North
- Thrissur → South
- Airport → East

The direction board tells you which road to follow. Similarly, a route table tells AWS where to send network traffic.

### Route Table Example

**Public Route Table**

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway (igw) |

This is a simplified example of a public subnet's route table.

### Understanding the two routes

**Route 1**

- Destination: `10.0.0.0/16`
- Target: `local`

Meaning: all traffic destined for the VPC's own CIDR range can be routed within the VPC.

**Route 2**

- Destination: `0.0.0.0/0`
- Target: `Internet Gateway`

Meaning: traffic destined for any IPv4 address not matched by a more specific route is directed to the Internet Gateway.

`0.0.0.0/0` means all IPv4 addresses.

---

## 7. Public Route Table vs Private Route Table

### Public Route Table

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | igw-12345 |

Used by public subnet resources that need internet connectivity.

### Private Route Table

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | nat-12345 |

Used by private subnet resources that need outbound internet access through a NAT Gateway.

> A private subnet does not require a NAT Gateway. If no outbound internet access is needed, its route table can contain only the local route and any other required internal routes.

---

## 8. How all these components work together

Let's take an example of an e-commerce website.

```
Customer's Browser
       |   Accesses website
       v
Internet Gateway
       |
       v
Public Subnet  →  EC2 Web Server
       |
       v
Private Subnet →  Database Server
```

### Explain the flow

1. A customer opens the e-commerce website.
2. The request reaches the Internet Gateway.
3. The route table directs traffic to the public subnet.
4. The EC2 web server receives the request.
5. The web server queries the database in the private subnet.
6. The database sends the response to the web server.
7. The web server responds to the customer.

The database is not directly exposed to the internet.

---

## 9. Classroom Practical: Identify Subnets and Route Tables

You can show these steps in the AWS Management Console.

### Step 1: Create a VPC

- Open AWS Console.
- Search for VPC.
- Click **Your VPCs**.
- Create a VPC.
- CIDR: `10.0.0.0/16`

### Step 2: Create Subnets

- Public Subnet: `10.0.1.0/24`
- Private Subnet: `10.0.2.0/24`

### Step 3: Create Internet Gateway

- Create an Internet Gateway.
- Attach it to your VPC.

### Step 4: Configure Public Route Table

- Create a route table.
- Add route: `0.0.0.0/0`
- Target: Internet Gateway.
- Associate it with the public subnet.

### Step 5: Configure Private Route Table

- Create another route table.
- Keep the local route.
- Associate it with the private subnet.

### Step 6: Launch EC2 Instances

- Launch one EC2 in the public subnet.
- Launch one EC2 in the private subnet.
