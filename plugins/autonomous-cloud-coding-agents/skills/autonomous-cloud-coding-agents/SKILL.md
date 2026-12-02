---
name: autonomous-cloud-coding-agents
description: "Set up autonomous cloud coding agents on AWS from scratch. Triggers on
  phrases like: set up autonomous agents on AWS, deploy coding agents to AWS, run background
  agents in the cloud, configure AWS for autonomous coding agents, install sample-autonomous-cloud-coding-agents,
  set up agent infrastructure on AWS, deploy AI agents with AgentCore, run Claude agents on AWS.
  Guides through the full setup: prerequisites, CDK deployment using AgentCore Runtime, GitHub
  App integration, IAM configuration, and verification."
---

# Autonomous Cloud Coding Agents on AWS

Guide users through setting up the
[sample-autonomous-cloud-coding-agents](https://aws-samples.github.io/sample-autonomous-cloud-coding-agents)
infrastructure on their own AWS account from scratch.

## Overview

Autonomous cloud coding agents run AI coding agents (such as Claude Code background agents)
entirely in AWS — no local machine required. The system uses:

- **Amazon Bedrock AgentCore Runtime** — fully managed agent compute (no ECS/VPC/NAT to manage)
- **Amazon Bedrock** — AI model access (Claude) for the agents
- **Amazon SQS** — task queue for distributing work to agents
- **Amazon S3** — workspace storage and artifact persistence
- **AWS IAM** — least-privilege roles for each agent and component
- **Amazon CloudWatch** — logs and metrics for all agent activity
- **AWS Secrets Manager** — secure storage for GitHub credentials

## Workflow

1. **Assess** — Verify prerequisites and AWS account readiness
2. **Configure** — Set up GitHub App and AWS parameter values
3. **Deploy** — Bootstrap CDK and deploy the infrastructure stack
4. **Verify** — Confirm all components are healthy
5. **Submit** — Run a sample task to validate end-to-end functionality

## Defaults

- Region: `eu-west-1` (default; say your preferred region to override — Claude 3.5 Sonnet is
  available in `us-east-1`, `us-west-2`, `eu-west-1`, and `ap-northeast-1`)
- Agent compute: AgentCore Runtime (fully managed; scales to zero when idle)
- Concurrency: governed by `maxConcurrentSessions` in the AgentCore agent definition (default: 10)
- Storage: S3-backed agent workspace per task invocation
- Networking: managed by AgentCore — no VPC, NAT Gateway, or container registry to configure

## Step 1: Assess Prerequisites

Confirm the following before proceeding:

```bash
# AWS CLI — version 2.x required
aws --version

# AWS credentials — must have AdministratorAccess or equivalent for CDK bootstrap
aws sts get-caller-identity

# Node.js — 18.x or higher
node --version

# AWS CDK CLI
cdk --version

# Docker — required for building the agent container image
docker --version

# Git
git --version
```

If any tool is missing, see [prerequisites.md](references/prerequisites.md) for install instructions.

**Required IAM permissions for deployment:**

The deploying identity needs permissions to create IAM roles, VPCs, ECS clusters, ECR repositories,
SQS queues, S3 buckets, Secrets Manager secrets, and CloudWatch log groups. `AdministratorAccess`
covers all of these; for least-privilege see [prerequisites.md](references/prerequisites.md).

## Step 2: Clone the Sample Repository

```bash
git clone https://github.com/aws-samples/sample-autonomous-cloud-coding-agents.git
cd sample-autonomous-cloud-coding-agents
npm install
```

## Step 3: Configure a GitHub App

The agents need a GitHub App to authenticate with GitHub (clone repos, create PRs, post comments).

1. Go to **GitHub → Settings → Developer settings → GitHub Apps → New GitHub App**
2. Set the following permissions:
   - **Repository permissions:** Contents (Read & write), Pull requests (Read & write),
     Issues (Read & write), Metadata (Read-only)
   - **Account permissions:** none required
   - **Subscribe to events:** Push, Pull request
3. Set **Webhook URL** to a placeholder (e.g., `https://example.com`) — update after deploy
4. Generate a **private key** and download the `.pem` file
5. Note the **App ID** shown after creation
6. Install the app on the target repository/organization

Store credentials in AWS Secrets Manager:

```bash
# Store the GitHub App private key
aws secretsmanager create-secret \
  --name "/autonomous-agents/github/private-key" \
  --secret-string file://your-app-name.YYYY-MM-DD.private-key.pem

# Store the App ID
aws secretsmanager create-secret \
  --name "/autonomous-agents/github/app-id" \
  --secret-string "YOUR_APP_ID"
```

See [github-app-setup.md](references/github-app-setup.md) for detailed instructions and
alternative authentication (PAT tokens for simpler dev setups).

## Step 4: Bootstrap CDK

If this is the first CDK deployment in your account/region:

```bash
cdk bootstrap aws://ACCOUNT_ID/REGION
# Example: cdk bootstrap aws://123456789012/us-east-1
```

## Step 5: Deploy the Infrastructure

```bash
# Review the stack that will be created
cdk diff

# Deploy (confirm prompts with y)
cdk deploy --all
```

The deployment creates:

- VPC with private/public subnets and NAT Gateway
- ECS cluster and Fargate task definition
- ECR repository with the agent container image
- SQS queue for task ingestion
- S3 bucket for workspace artifacts
- IAM roles for agent execution (least privilege)
- CloudWatch log groups

Deployment takes approximately **10–15 minutes**.

After deployment, CDK outputs the:

- **Task queue URL** — for submitting agent tasks
- **Webhook endpoint** — update your GitHub App webhook URL
- **ECR repository URI** — for pushing custom agent images

## Step 6: Verify the Deployment

```bash
# Check ECS cluster health
aws ecs describe-clusters --clusters autonomous-agents-cluster \
  --query 'clusters[0].{Status:status,ActiveServices:activeServicesCount}'

# Check task queue is reachable
aws sqs get-queue-attributes \
  --queue-url $(aws cloudformation describe-stacks \
    --stack-name AutonomousAgentsStack \
    --query 'Stacks[0].Outputs[?OutputKey==`TaskQueueUrl`].OutputValue' \
    --output text) \
  --attribute-names All

# Tail CloudWatch logs for the first few minutes
aws logs tail /ecs/autonomous-agents --follow
```

See [verification.md](references/verification.md) for a full health-check checklist.

## Step 7: Submit a Test Task

```bash
# Send a minimal test task
aws sqs send-message \
  --queue-url "TASK_QUEUE_URL" \
  --message-body '{
    "task": "Create a file called hello.txt with the content Hello from an autonomous agent!",
    "repo": "owner/repository-name",
    "branch": "main"
  }'
```

Watch the CloudWatch logs for the agent picking up the task. Within a few minutes, the agent should
open a pull request on the target repository.

## MCP Servers

This plugin does not include MCP servers — the agents are infrastructure, not tools.
For AWS architecture guidance while deploying, pair with the `deploy-on-aws` plugin.

## References

- [Prerequisites and tool install](references/prerequisites.md)
- [GitHub App setup (detailed)](references/github-app-setup.md)
- [AWS architecture deep-dive](references/aws-architecture.md)
- [Post-deploy verification checklist](references/verification.md)
- [Cost estimation](references/cost-estimation.md)
- [Troubleshooting common issues](references/troubleshooting.md)
