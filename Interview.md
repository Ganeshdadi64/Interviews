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
