# Prerequisites

## Required Tools

### AWS CLI v2

```bash
# macOS
brew install awscli

# Linux (x86_64)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install

# Windows — download from https://aws.amazon.com/cli/
```

Configure credentials:

```bash
aws configure
# AWS Access Key ID: ...
# AWS Secret Access Key: ...
# Default region name: us-east-1
# Default output format: json
```

Or use IAM Identity Center (SSO):

```bash
aws configure sso
aws sso login --profile YOUR_PROFILE
```

### Node.js 18+

```bash
# macOS/Linux — using nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
nvm install 20
nvm use 20

# Windows — download from https://nodejs.org/
```

### AWS CDK CLI

```bash
npm install -g aws-cdk
cdk --version  # should print 2.x.x
```

### Docker

Required to build and push the agent container image.

```bash
# macOS — Docker Desktop: https://www.docker.com/products/docker-desktop/
# Linux
sudo apt-get install docker.io  # Debian/Ubuntu
sudo systemctl start docker
sudo usermod -aG docker $USER   # run Docker without sudo (re-login after)
```

### Git

```bash
# macOS
brew install git
# Linux
sudo apt-get install git
```

---

## AWS Account Requirements

### CDK Bootstrap

CDK requires a one-time bootstrap per account/region before deploying stacks:

```bash
aws sts get-caller-identity  # confirm you're in the right account
cdk bootstrap aws://ACCOUNT_ID/REGION
```

This creates an S3 bucket and ECR repository used by CDK during deployments.

### IAM Permissions for Deployment

The minimum IAM permissions needed to deploy the stack:

| Service         | Actions needed                                        |
| --------------- | ----------------------------------------------------- |
| IAM             | CreateRole, AttachRolePolicy, PutRolePolicy, PassRole |
| EC2/VPC         | CreateVpc, CreateSubnet, CreateNatGateway, etc.       |
| ECS             | CreateCluster, RegisterTaskDefinition, CreateService  |
| ECR             | CreateRepository, PutImage, GetAuthorizationToken     |
| SQS             | CreateQueue, SetQueueAttributes                       |
| S3              | CreateBucket, PutBucketPolicy                         |
| Secrets Manager | CreateSecret, PutSecretValue                          |
| CloudWatch      | CreateLogGroup, PutRetentionPolicy                    |
| CloudFormation  | CreateStack, UpdateStack, DescribeStacks              |
| Bedrock         | InvokeModel (for the agent execution role)            |

The simplest option is `AdministratorAccess` for the deployment user/role.

For least-privilege, create a deployment role with these permissions and
attach it via `aws configure --profile deploy`.

### Amazon Bedrock Model Access

The agents use Claude models via Amazon Bedrock. Enable model access before deploying:

1. Open the [Bedrock console](https://console.aws.amazon.com/bedrock/home)
2. Go to **Model access** in the left nav
3. Click **Manage model access**
4. Enable **Claude 3.5 Sonnet** (or the model referenced in the CDK stack)
5. Click **Request model access** — approval is usually instant

---

## GitHub Requirements

- A GitHub account with permission to create GitHub Apps (or a repository-scoped PAT)
- A target repository for the agents to work in
- The repository must be accessible from AWS (public, or use GitHub Enterprise with VPN)

## Cost Estimate (Dev Setup)

| Component            | Approx. monthly cost (dev, low usage) |
| -------------------- | ------------------------------------- |
| ECS Fargate Spot     | $5–15 (depends on task volume)        |
| NAT Gateway          | $32 (1 AZ)                            |
| Bedrock (Claude)     | Variable — pay per token              |
| SQS                  | < $1                                  |
| S3 + ECR             | < $5                                  |
| Secrets Manager      | < $1                                  |
| **Total (estimate)** | **~$45–55/month + Bedrock usage**     |

See [cost-estimation.md](cost-estimation.md) for production sizing.
