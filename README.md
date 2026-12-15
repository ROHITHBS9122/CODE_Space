# CODE_Space

1. Serverless Application using Amazon S3 and AWS Step Functions
Definition:
Amazon S3 is used to store files, AWS Lambda executes serverless functions, and AWS Step Functions coordinates multiple functions to automate application workflows.

Procedure:
1. Login to AWS Management Console and open Amazon S3.
2. Create an S3 bucket to store application files.
3. Open AWS Lambda and create two functions: ValidateFile and ProcessFile.
4. Write and deploy Python code in both Lambda functions.
5. Open AWS Step Functions and create a state machine.
6. Add both Lambda functions to the workflow in sequence.
7. Configure Amazon EventBridge to trigger the workflow when a file is uploaded to S3.
8. Upload a sample file to S3 and verify successful execution in Step Functions.
9. Launch and Manage Linux EC2 Instance using SSH
Definition:
Amazon EC2 (Elastic Compute Cloud) is an AWS service that provides virtual servers in the cloud. SSH is used to securely access and manage the Linux server remotely.

Procedure:
1. Login to AWS Management Console and open EC2.
2. Click Launch Instance.
3. Enter the instance name and select Amazon Linux 2023 AMI.
4. Select the instance type (t2.micro or t3.micro).
5. Create and download an SSH key pair in .pem format.
6. Configure security group to allow SSH traffic on port 22.
7. Click Launch Instance and wait until its status becomes Running.
8. Copy the Public IPv4 address and connect using SSH through Git Bash.
9. Execute Linux commands such as pwd, ls, mkdir and whoami.
10. Disconnect using exit and stop the EC2 instance.
11. Design and Implement a DynamoDB Database Solution
Definition:
Amazon DynamoDB is a fully managed NoSQL database service used to store, manage and retrieve application data efficiently with high scalability and performance.

Procedure:
1. Login to AWS Management Console and open DynamoDB.
2. Click Create Table.
3. Enter the table name and configure the partition key and sort key.
4. Select On-demand capacity mode and create the table.
5. Open Explore Table Items and click Create Item.
6. Insert sample application data such as name, age, email and other details.
7. Use Scan or Query to retrieve stored records.
8. Use Edit Item to update records.
9. Use Delete Item to remove records.
10. Verify the CRUD operations successfully
