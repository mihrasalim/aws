# AWS Lambda and Serverless Computing

## 1. What is Serverless Computing?

Serverless computing is a cloud computing model where AWS manages the underlying servers, operating system, infrastructure and scaling.

You don't need to manually:

- Create EC2 instances
- Install operating systems
- Configure web servers
- Manage server maintenance
- Scale servers

You simply write your code, and AWS executes it when required.

> **Important:** Serverless doesn't mean there are no servers. It means AWS manages them for you.

## 2. What is AWS Lambda?

AWS Lambda is a serverless compute service that lets you run code without provisioning or managing servers.

You upload your code as a Lambda function, and AWS executes it when a specific event occurs. For example:

1. An EC2 instance needs to be stopped.
2. A scheduled event triggers Lambda.
3. Lambda executes Python code.
4. The EC2 instance is stopped.

## 3. How AWS Lambda Works

```
Event / Trigger  -->  AWS Lambda          -->  AWS Service
(something happens)   (runs your code)         (performs the operation)
```

### Lambda Triggers

| AWS Service | Example |
|---|---|
| Amazon S3 | Upload an image |
| EventBridge | Run code every day |
| API Gateway | Handle HTTP requests |
| DynamoDB | React to database changes |
| SQS | Process queued messages |
| SNS | Process notifications |

## 4. Real-World Use Cases

1. **Automatic image resizing:** When a user uploads an image to S3, Lambda resizes it and saves the thumbnail.
2. **EC2 automation:** Start or stop EC2 instances on a schedule.
3. **Backend application:** Run backend code when users access an application through an API.
4. **Monitoring and automation:** React to monitoring events and perform corrective actions.

## 5. Practical Demo: Stop an EC2 Instance with Lambda

**Scenario:** You have an EC2 instance running 24/7 and want Lambda to stop it automatically.

### Step 1: Create an IAM Role

Lambda needs permission to stop your EC2 instance.

1. Open the AWS Console.
2. Go to **IAM → Roles**.
3. Click **Create role**.
4. Select **AWS service**.
5. Select **Lambda**.
6. Attach `AmazonEC2FullAccess` (for this initial lab only).
7. Also attach `AWSLambdaBasicExecutionRole`, so the function can write logs to CloudWatch.
8. Name the role `Lambda-EC2-Role`.
9. Create the role.

> **Production:** Replace `AmazonEC2FullAccess` with a custom least-privilege policy that allows only `ec2:StopInstances` on the intended instance.

### Step 2: Create the Lambda Function

1. Open **AWS Lambda**.
2. Click **Create function**.
3. Select **Author from scratch**.
4. Function name: `Stop-EC2-Instance`
5. Runtime: **Python 3.14**
6. Expand **Change default execution role**.
7. Select **Use an existing role**.
8. Choose `Lambda-EC2-Role`.
9. Click **Create function**.

### Step 3: Write the Python Code

Replace the default code with:

```python
import boto3

ec2 = boto3.client('ec2', region_name='ap-south-1')

def lambda_handler(event, context):

    instance_id = 'i-xxxxxxxxxxxxxxxxx'

    response = ec2.stop_instances(
        InstanceIds=[instance_id]
    )

    print("EC2 instance stopping:", instance_id)

    return {
        'statusCode': 200,
        'body': 'EC2 instance stop request successful'
    }
```

Replace `i-xxxxxxxxxxxxxxxxx` with your actual EC2 instance ID.

### Step 4: Deploy and Test

1. Click **Deploy**.
2. Click **Test**.
3. Create a test event named `StopEC2Test`.
4. Click **Save**.
5. Click **Test** again.

**Expected result:**

- The Lambda function executes.
- AWS sends a stop request to EC2.
- The instance moves from **Running → Stopping → Stopped**.

### Step 5: Automate with EventBridge

Now make the function run without clicking **Test**.

1. Open your Lambda function.
2. Select **Add trigger**.
3. Choose **EventBridge (CloudWatch Events)**.
4. Select **Create a new rule**.
5. Rule name: `Stop-EC2-Every-Night`
6. Select **Schedule expression** and enter:

   ```
   cron(30 16 * * ? *)
   ```

   This runs every day at 16:30 UTC, which is 10:00 PM IST.

7. Add the trigger.

Your Lambda function now runs automatically every night.

> **Note:** Make sure the EC2 instance is in the region set in the code and that the execution role has the necessary permissions.

## 6. Lambda vs EC2

| Feature | EC2 | Lambda |
|---|---|---|
| Server management | You manage | AWS manages |
| Operating system | You manage | AWS manages |
| Execution | Runs continuously if configured | Runs when invoked |
| Scaling | You configure it | Automatic |
| Billing | Instance running time | Requests and execution duration |
| Best for | Full server control | Event-driven tasks |

## 7. Important Lambda Concepts

| Concept | Meaning |
|---|---|
| Function | Your executable code |
| Runtime | Language environment |
| Trigger | Event that invokes Lambda |
| Execution role | IAM permissions for Lambda |
| Handler | Entry point of your code |
| Timeout | Maximum execution time |
| Memory | Memory allocated to the function |
| CloudWatch | Logs and monitoring |
