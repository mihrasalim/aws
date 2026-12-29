# AWS Serverless — AWS Lambda

## 1. What is Serverless?

Serverless is a cloud computing model where developers can run applications without directly managing servers.

In AWS, **AWS Lambda** is one of the main serverless services.

Even though it is called serverless, servers still exist. AWS manages the servers, operating system, infrastructure, and capacity for you.

### Traditional EC2 vs Serverless Lambda

| EC2 | AWS Lambda |
|---|---|
| You manage the server | AWS manages the infrastructure |
| You install OS and software | You provide function code and configuration |
| Instance runs until stopped | Code executes when triggered |
| Pay for instance running time | Pay based on requests and execution duration |
| Scaling needs configuration | Automatically scales with demand |
| Suitable for long-running applications | Suitable for event-driven tasks |

---

## 2. What is AWS Lambda?

AWS Lambda is a serverless compute service that runs your code in response to events without requiring you to provision or manage servers.

**Simple definition for students:** AWS Lambda is a compute service that executes code automatically when an event occurs.

### Example

Imagine you have an e-commerce website. When a user uploads a product image to S3:

1. The user uploads an image.
2. S3 generates an event.
3. The event triggers AWS Lambda.
4. Lambda executes your Python code.
5. The code resizes the image.
6. The resized image is stored in another S3 bucket.

You don't need to create an EC2 instance for this task.

---

## 3. AWS Lambda Architecture

```mermaid
flowchart LR
    A[User] --> B[Amazon S3]
    B --> C[S3 Event Notification]
    C --> D[AWS Lambda Function<br/>Image Processing]
    D --> E[Processed Images in S3]
```

**Lambda execution flow:**

- **Event Source:** Generates an event.
- **Lambda Function:** Your code.
- **Runtime:** Environment that executes your code.
- **Execution Role:** IAM permissions for accessing AWS services.
- **Trigger:** Mechanism that invokes the function.

---

## 4. AWS Lambda Triggers

A trigger is an event or action that causes a Lambda function to execute.

| AWS Service | Trigger Example |
|---|---|
| Amazon S3 | File uploaded |
| API Gateway | HTTP API request received |
| Amazon EventBridge | Scheduled event or AWS event |
| Amazon DynamoDB | Table data changes |
| Amazon SQS | Message received in queue |
| Amazon SNS | Notification published |

### Real-world examples

- **S3 → Lambda:** Automatically resize uploaded images.
- **API Gateway → Lambda:** Process an API request.
- **EventBridge → Lambda:** Run a task every day.
- **SQS → Lambda:** Process queued messages.
- **DynamoDB → Lambda:** React to database changes.

---

## 5. Practical Demo — Create AWS Lambda Function

Let's create a simple Python Lambda function.

### Step 1: Open AWS Lambda

1. Log in to the AWS Management Console.
2. Search for **Lambda**.
3. Click **Create function**.
4. Select **Author from scratch**.

### Step 2: Configure the function

| Configuration | Value |
|---|---|
| Function name | `hello-devops` |
| Runtime | Python 3.12 |
| Architecture | x86_64 |
| Execution role | Create a new role with basic Lambda permissions |

### Step 3: Write the code

```python
import json

def lambda_handler(event, context):
    print("Hello DevOps Students!")
    return {
        'statusCode': 200,
        'body': json.dumps('Welcome to AWS Lambda!')
    }
```

### Step 4: Deploy and test

1. Click **Deploy**.
2. Click **Test**.
3. Create a test event using an empty JSON object:

```json
{}
```

**Expected output:**

```json
{
  "statusCode": 200,
  "body": "\"Welcome to AWS Lambda!\""
}
```

The output above is the returned response object. The Lambda console also displays the execution status and logs.

---

## 6. Important AWS Lambda Concepts

| Concept | Explanation |
|---|---|
| Function | Code executed by Lambda |
| Runtime | Python, Node.js, Java, etc. |
| Handler | Entry point of your function |
| Event | Input data received by the function |
| Context | Information about the execution |
| Timeout | Maximum allowed execution duration |
| Memory | Memory allocated to the function |
| Execution Role | IAM role that grants AWS permissions |
| CloudWatch Logs | Stores execution logs |
| Concurrency | Number of function executions running simultaneously |

### Lambda Handler

In this code:

```python
def lambda_handler(event, context):
```

- `lambda_handler` → Function entry point.
- `event` → Input data from the trigger.
- `context` → Runtime information about the invocation.

### Timeout

Lambda functions have a configurable timeout. The maximum execution timeout is **15 minutes**.

For example:

- Image resizing → Lambda
- Daily report generation → Lambda
- Long-running application server → EC2 or another suitable compute service

---

## 7. AWS Lambda Pricing

### Pay per use

AWS Lambda pricing is primarily based on:

- Number of requests
- Execution duration
- Memory allocated

### Example

Suppose a Lambda function:

- Executes 1,000 times.
- Uses 512 MB memory.
- Runs for 2 seconds per execution.

**Total execution duration:**

```
1000 × 2 = 2000 seconds
```

**Total compute:**

```
0.5 GB × 2000 seconds = 1000 GB-seconds
```

AWS Lambda has a Free Tier allowance subject to the applicable account and pricing terms. API Gateway, S3, and other connected services may incur separate charges.
