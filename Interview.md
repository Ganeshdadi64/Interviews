# Jenkins Interview Questions and Answers

---

# 1️⃣ How do you connect Jenkins to an EC2 machine?

## What the Interviewer Is Asking

The interviewer wants to check your **DevOps and deployment knowledge**.

👉 How can a CI/CD tool trigger commands or deployments on a remote server like an EC2 instance?

This involves **SSH authentication, Jenkins credentials, and pipeline configuration**.

---

## Complete Explanation

To connect Jenkins to an EC2 machine, we typically use **SSH (Secure Shell)** so Jenkins can execute commands on the remote server.

The common process is:

1. Launch an EC2 instance.
2. Use an SSH key pair for authentication.
3. Add the private key to Jenkins credentials.
4. Use Jenkins pipeline to connect to the EC2 instance.
5. Execute deployment commands remotely.

The remote server is created using **Amazon Elastic Compute Cloud (EC2)** and the CI/CD automation is handled by **Jenkins**.

---

## Step 1: Create an EC2 Instance

Launch an EC2 instance in AWS.

Example configuration:


Instance Type: t2.micro
Operating System: Amazon Linux / Ubuntu
Security Group: Allow SSH (Port 22)


Example connection command from local machine:

```bash
ssh -i mykey.pem ec2-user@3.110.25.100
Step 2: Install Required Software on EC2

Prepare the server to receive deployments.

sudo yum update -y
sudo yum install docker git -y

Start and enable Docker:

sudo systemctl start docker
sudo systemctl enable docker
Step 3: Add EC2 SSH Key in Jenkins

Open the Jenkins dashboard and navigate to:

Manage Jenkins
   → Credentials
   → Global
   → Add Credentials

Select the following credential type:

Kind: SSH Username with private key

Example configuration:

Username: ec2-user
Private Key: paste contents of mykey.pem
ID: ec2-server-key
Description: EC2 SSH Access

Now Jenkins can authenticate securely with the EC2 instance.

Step 4: Use Jenkins Pipeline to Connect to EC2

In a Jenkins pipeline, we use SSH to run commands on the EC2 instance.

Example pipeline stage:

stage('Deploy to EC2') {
    steps {
        sshagent(['ec2-server-key']) {
            sh '''
            ssh -o StrictHostKeyChecking=no ec2-user@3.110.25.100 "
            docker pull myrepo/myapp:latest
            docker stop myapp || true
            docker rm myapp || true
            docker run -d -p 80:8080 --name myapp myrepo/myapp:latest
            "
            '''
        }
    }
}
What Happens in This Pipeline

Jenkins retrieves the SSH private key from its credentials store.

Jenkins connects to the EC2 instance using SSH.

It executes deployment commands on the remote server.

The application container is updated or restarted.

Example Deployment Flow
Developer Push Code
        │
        ▼
      Git Repository
        │
        ▼
      Jenkins Pipeline
        │
   Build & Test Application
        │
        ▼
 Build Docker Image
        │
        ▼
 Push Image to Registry
        │
        ▼
 Connect to EC2 via SSH
        │
        ▼
 Deploy Application

```
# DevOps Interview Questions and Answers

---

# 1️⃣ How does Jenkins authenticate to AWS?

## What the Interviewer Is Asking

The interviewer wants to check your **understanding of secure authentication between CI/CD tools and cloud platforms**.

👉 How does a CI/CD tool like Jenkins securely access AWS services such as **EC2, ECR, S3, or EKS** to perform deployments and automation tasks?

---

## Explanation

Jenkins authenticates to AWS using **AWS credentials managed by AWS Identity and Access Management (IAM)**.

These credentials allow Jenkins to perform operations such as:

* Pushing Docker images to ECR
* Deploying applications to EC2
* Deploying applications to EKS
* Accessing S3 buckets
* Running AWS CLI commands

There are three common ways Jenkins authenticates to AWS:

1. Using **AWS Access Key and Secret Access Key**
2. Using **AWS CLI configuration on the Jenkins server**
3. Using **IAM Roles attached to the Jenkins EC2 instance (Best Practice)**

The authentication and permission management is handled by **AWS IAM**, while automation is performed by **Jenkins**.

---

# Method 1: Using AWS Access Keys

This is the most common method used in CI/CD pipelines.

AWS generates two credentials:

```
Access Key ID
Secret Access Key
```

These credentials are created from an **IAM user** and then stored securely in Jenkins.

---

## Step 1: Create an IAM User

Go to the AWS console and navigate to:

```
IAM → Users → Create User
```

Example configuration:

```
Username: jenkins-user
Access Type: Programmatic Access
```

Attach required permissions depending on your use case:

```
AmazonEC2FullAccess
AmazonECRFullAccess
AmazonS3FullAccess
```

After the user is created, AWS generates:

```
Access Key ID
Secret Access Key
```

These credentials will be used by Jenkins.

---

## Step 2: Add AWS Credentials in Jenkins

Open Jenkins dashboard and navigate to:

```
Manage Jenkins
   → Credentials
   → Global
   → Add Credentials
```

Choose the credential type:

```
Kind: AWS Credentials
```

Example configuration:

```
Access Key ID: AKIAxxxxxxxx
Secret Access Key: xxxxxxxxx
ID: aws-jenkins-credentials
Description: AWS access for Jenkins
```

Jenkins securely stores these credentials in its credential store.

---

## Step 3: Use AWS Credentials in Jenkins Pipeline

In a Jenkins pipeline, these credentials can be used to run AWS CLI commands.

Example pipeline stage:

```
stage('Authenticate to AWS') {
    steps {
        withCredentials([[
            $class: 'AmazonWebServicesCredentialsBinding',
            credentialsId: 'aws-jenkins-credentials'
        ]]) {
            sh 'aws sts get-caller-identity'
        }
    }
}
```

This command verifies that Jenkins is authenticated to AWS.

---

# Method 2: Using AWS CLI Configuration

Another approach is configuring AWS CLI directly on the Jenkins server.

Run the following command on the Jenkins machine:

```
aws configure
```

Provide the required information:

```
AWS Access Key ID
AWS Secret Access Key
Default Region
Output Format
```

AWS CLI stores these credentials in:

```
~/.aws/credentials
```

Example credentials file:

```
[default]
aws_access_key_id=AKIAxxxxxxxx
aws_secret_access_key=xxxxxxxxxxxx
```

After configuration, Jenkins jobs can run AWS commands such as:

```
aws s3 ls
aws ec2 describe-instances
aws ecr get-login-password
```

---

# Method 3: Using IAM Role (Best Practice)

The most secure and recommended method is using **IAM Roles**.

Instead of storing credentials in Jenkins:

1. Create an IAM role with required permissions.
2. Attach the role to the EC2 instance running Jenkins.
3. AWS automatically provides temporary credentials to that instance.

Example permissions attached to the role:

```
AmazonEC2FullAccess
AmazonECRFullAccess
AmazonS3ReadOnlyAccess
```

Now Jenkins can run AWS CLI commands without storing any credentials.

Example command:

```
aws ecr get-login-password
```

AWS automatically authenticates using the attached IAM role.

---

# Example CI/CD Authentication Flow

```
Developer Push Code
        │
        ▼
      Git Repository
        │
        ▼
      Jenkins Pipeline
        │
Authenticate to AWS
        │
        ▼
Push Docker Image to ECR
        │
        ▼
Deploy Application to EC2 / EKS
```

---

# Short Interview Answer

**Jenkins authenticates to AWS using IAM credentials such as Access Key ID and Secret Access Key stored in Jenkins credentials. The recommended and most secure approach is attaching an IAM Role to the Jenkins EC2 instance so it can access AWS services without storing static credentials.**

