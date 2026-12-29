# AWS EC2: Instance Types, AMIs, Key Pairs & User Data

*AWS Cloud Computing • Beginner-Friendly Teaching Notes*

---

## 1. What is Amazon EC2?

Amazon EC2 stands for **Elastic Compute Cloud**.

It is an AWS service that allows us to create virtual servers in the cloud.

Instead of purchasing a physical server, we can launch a virtual machine in AWS and use it to host applications, websites, databases, or DevOps tools.

### Real-world example

Imagine you want to host a website. You need:

- CPU to process requests.
- RAM to run applications.
- Storage to store files.
- Operating system such as Ubuntu.
- Network connectivity.

EC2 provides these resources as a virtual server.

---

## 2. EC2 Instance Types

### What is an Instance Type?

An EC2 Instance Type defines the hardware resources allocated to your virtual server.

It determines:

- vCPU (virtual CPU)
- RAM (memory)
- Network performance
- Storage capabilities

### Common EC2 instance families

| Instance Family | Purpose | Example Use Case |
|---|---|---|
| T family | General purpose, burstable | Small websites, labs |
| M family | General purpose | Application servers |
| C family | Compute optimized | CPU-intensive applications |
| R family | Memory optimized | Memory-heavy applications |
| P family | GPU accelerated | AI/ML, GPU computing |
| G family | GPU accelerated | Graphics, ML inference |
| I family | Storage optimized | High I/O workloads |

### Instance type naming

Example: `t3.medium`

- `t3` → Family
- `medium` → Size

`t3.medium` = T3 general-purpose family + medium size

### Example instance specifications

| Instance | vCPU | RAM |
|---|---|---|
| t3.micro | 2 | 1 GiB |
| t3.small | 2 | 2 GiB |
| t3.medium | 2 | 4 GiB |
| t3.large | 2 | 8 GiB |
| m5.large | 2 | 8 GiB |
| c5.large | 2 | 4 GiB |

> These are examples; available instance families and specifications depend on the AWS Region.

### How to explain to students

Think about a computer at home:

- Small computer → `t3.micro`
- Medium computer → `t3.medium`
- High CPU computer → Compute Optimized
- High RAM computer → Memory Optimized

The instance type is like selecting the configuration of your computer.

---

## 3. AMI (Amazon Machine Image)

### What is an AMI?

AMI stands for **Amazon Machine Image**.

An AMI is a template used to launch an EC2 instance. It contains the information required to create a virtual server, including:

- Operating system
- Pre-installed software (if included)
- Configuration settings
- Root volume configuration

### Real-world example

Imagine you are installing Ubuntu on a computer. Normally, you need an Ubuntu ISO file to install the OS.

In AWS, an AMI serves as the starting template for launching an EC2 instance.

### Common AMI types

| AMI | Description |
|---|---|
| Amazon Linux | AWS-provided Linux OS |
| Ubuntu AMI | Ubuntu server |
| Windows Server AMI | Windows operating system |
| Red Hat Enterprise Linux AMI | Enterprise Linux |
| Custom AMI | Your own configured server image |

### How AMI works

```mermaid
flowchart LR
    A[Select AMI: Ubuntu] --> B[Select Instance Type: t3.micro]
    B --> C[Configure Key Pair]
    C --> D[Launch EC2]
    D --> E[Ubuntu EC2 Instance Running]
```

### Custom AMI example

Suppose you configure a server with:

- Ubuntu
- Apache
- Docker
- Jenkins

You can create a custom AMI from that configured instance. Then you can launch multiple EC2 instances using the same AMI.

This is useful for creating consistent servers and scaling applications.

---

## 4. EC2 Key Pairs

### What is a Key Pair?

An EC2 Key Pair is used for secure authentication when connecting to an EC2 instance.

A key pair contains two keys:

- Public Key
- Private Key

### Public Key vs Private Key

| Public Key | Private Key |
|---|---|
| Stored on the EC2 instance | Stored on your local computer |
| Used to verify authentication | Used to prove your identity |
| Can be shared in the appropriate authentication process | Must be kept secret |
| Commonly associated with `.pub` | AWS downloads private key as `.pem` |

### Real-world example

Think of a key pair like a lock and a key.

- Public key = Lock
- Private key = Physical key

You place the lock on the server. You keep the private key with yourself. Only someone possessing the corresponding private key can authenticate through that key-based method.

### How SSH connection works

```mermaid
flowchart LR
    A[Your Laptop<br/>Private Key: ubuntu.pem] --> B[SSH Authentication]
    B --> C[EC2 Instance<br/>Public Key Verification]
    C --> D[SSH Login Successful]
```

### Practical: Connect to Ubuntu EC2

**Step 1:** Download your key pair during EC2 launch.

Example filename: `ubuntu.pem`

**Step 2:** Set correct permissions on Linux:

```bash
chmod 400 ubuntu.pem
```

**Step 3:** Connect to EC2:

```bash
ssh -i ubuntu.pem ubuntu@<PUBLIC-IP>
```

Example:

```bash
ssh -i ubuntu.pem ubuntu@13.234.XX.XX
```

> For Amazon Linux, the default username is usually `ec2-user`. For Ubuntu, it is usually `ubuntu`.

**Important:**

- Never share your private key.
- Do not upload private keys to GitHub.
- If a private key is lost, AWS cannot retrieve that original private key for you.

---

## 5. User Data (Bootstrap Scripts)

### What is User Data?

EC2 User Data is a feature that allows us to execute scripts automatically when an EC2 instance is launched.

It is used to automate the initial configuration of a server.

For example, when launching an Ubuntu EC2 instance, we can automatically:

- Install Apache
- Install Docker
- Install Git
- Create users
- Configure applications
- Start services

This process is called **Bootstrap Automation**.

### Real-world example

Imagine you are a DevOps engineer. You need to launch 10 EC2 instances and install Apache on all of them.

**Without User Data:**

1. Launch 10 EC2 instances.
2. SSH into each server.
3. Install Apache manually.
4. Start Apache manually.

**With User Data:**

1. Launch 10 EC2 instances.
2. Provide the bootstrap script.
3. Apache gets installed and started automatically.

### Practical: Install Apache automatically using User Data

*Student Lab*

**Step 1: Launch an Ubuntu EC2 instance**

Go to: **AWS Console → EC2 → Launch Instance**

Choose:

- AMI: Ubuntu
- Instance Type: `t3.micro` (or another suitable type)
- Key Pair: Select or create one
- Security Group: Allow HTTP port 80

**Step 2: Enter User Data**

During launch, go to: **Advanced Details → User Data**

Paste this script:

```bash
#!/bin/bash

# Update package repository
apt-get update -y

# Install Apache
apt-get install -y apache2

# Create a custom website
echo "<h1>Welcome to AWS EC2</h1>" > /var/www/html/index.html

# Start Apache
systemctl enable apache2
systemctl start apache2
```

**Step 3: Launch the instance**

AWS automatically runs the User Data script during the instance's initial boot (for a typical Linux AMI configured with cloud-init).

**Step 4: Access the website**

Open a browser and enter:

```
http://<EC2-PUBLIC-IP>
```

Expected output:

> **Welcome to AWS EC2**
> Apache Web Server Successfully Installed

**Step 5: Verify User Data execution**

Connect to the instance using SSH:

```bash
ssh -i ubuntu.pem ubuntu@<PUBLIC-IP>
```

Check Apache:

```bash
sudo systemctl status apache2
```

Check the User Data log:

```bash
sudo cat /var/log/cloud-init-output.log
```

### Important User Data concepts

| Feature | Description |
|---|---|
| Purpose | Initial server configuration |
| Script type | Shell script for Linux |
| Execution | Typically runs on first boot |
| Default Linux execution user | root |
| Common use | Software installation and automation |
| Re-run behavior | Usually not executed again on reboot by default |
| Log file | `/var/log/cloud-init-output.log` |

> **Warning:** User Data scripts may contain sensitive information. Avoid embedding passwords, access keys, or other secrets in them.

---

## 6. Complete EC2 Launch Workflow

```mermaid
flowchart TB
    A[Launch EC2 Instance] --> B[Select AMI]
    B --> C[Select Instance Type]
    C --> D[Select Key Pair]
    D --> E[Configure Network & Security Group]
    E --> F[Enter User Data Script]
    F --> G[Launch Instance]
    G --> H[EC2 Boot Process]
    H --> I[User Data Executes]
    I --> J[Apache Installed]
    J --> K[Website Running]
```

---

## Quick Revision for Students

| Concept | Meaning | Example |
|---|---|---|
| EC2 | Virtual server | Cloud Ubuntu server |
| Instance Type | Hardware configuration | `t3.micro` |
| AMI | OS/server template | Ubuntu AMI |
| Key Pair | Secure SSH authentication | `ubuntu.pem` |
| User Data | Startup automation script | Install Apache |
