# AWS Architecture

## Overview

The autonomous cloud coding agents system follows an event-driven, containerized architecture.
A task submitted to an SQS queue triggers an ECS Fargate task that runs the AI coding agent,
clones the target repository, executes the requested coding task, and opens a pull request.

```
GitHub (webhook/PAT)
        │
        ▼
    SQS Queue ──────────────────────────────────────┐
        │                                           │
        ▼                                           │
  ECS Fargate Task                         CloudWatch Logs
  (agent container)                                 │
        │                                           │
        ├── pulls model via Amazon Bedrock           │
        ├── clones repo via GitHub App/PAT           │
        ├── writes workspace to S3/EFS               │
        └── opens PR via GitHub App                  │
                                                     │
  IAM Role ─────────────────────────────────────────┘
  (least privilege: Bedrock + SQS + S3)
```

## Component Details

### Amazon SQS (Task Queue)

- **Standard queue** (at-least-once delivery) or **FIFO queue** (exactly-once, ordered)
- Each message contains the task description, target repo, and branch
- **Visibility timeout**: set to agent execution time + buffer (default: 1 hour)
- **Dead-letter queue (DLQ)**: catches messages that fail after `maxReceiveCount` retries
- Agents poll the queue; ECS scales based on queue depth (optional — via Application Auto Scaling)

### Amazon ECS Fargate

- **Cluster**: isolated namespace for all agent tasks
- **Task definition**: CPU/memory spec + container image + IAM task role + log config
- **Task role**: grants the running container access to Bedrock, SQS, S3, Secrets Manager
- **Execution role**: grants ECS itself the ability to pull images from ECR and write logs
- **Fargate Spot**: ~70% cost reduction vs on-demand; acceptable for dev (may be interrupted)
- **Networking**: private subnet with NAT Gateway (agents need outbound internet for GitHub/Bedrock)

**Recommended sizing (per agent task):**

| Scenario        | CPU      | Memory |
| --------------- | -------- | ------ |
| Dev/small tasks | 0.5 vCPU | 1 GB   |
| Standard tasks  | 1 vCPU   | 2 GB   |
| Large codebases | 2 vCPU   | 4 GB   |

### Amazon ECR (Container Registry)

- Stores the agent container image
- **Lifecycle policy**: retain last 10 images (saves storage cost)
- Image scanning enabled by default (Clair-based vulnerability scanning)
- ECS pulls images on each task start — keep images slim for fast startup

### Amazon Bedrock

- Agents call Bedrock's `InvokeModel` API to access Claude
- The agent's IAM task role needs: `bedrock:InvokeModel` on the target model ARN
- Throughput: use **On-Demand** for dev; **Provisioned Throughput** for production SLAs
- Region: deploy in a region where the target model is available
  (Claude 3.5 Sonnet: `us-east-1`, `us-west-2`, `eu-west-1`, `ap-northeast-1`)

### Amazon S3 (Workspace Storage)

- Each agent task gets an isolated prefix: `s3://bucket/tasks/{task-id}/`
- Used for: cloned repository snapshots, intermediate outputs, final artifacts
- **Lifecycle policy**: expire task workspaces after 30 days
- **Encryption**: SSE-S3 by default; use SSE-KMS for regulated workloads

### AWS Secrets Manager

Stores sensitive configuration:

| Secret path                                 | Contents                     |
| ------------------------------------------- | ---------------------------- |
| `/autonomous-agents/github/private-key`     | GitHub App private key (PEM) |
| `/autonomous-agents/github/app-id`          | GitHub App ID                |
| `/autonomous-agents/github/installation-id` | GitHub App installation ID   |

The ECS task role gets `secretsmanager:GetSecretValue` on these paths only.

### Amazon VPC

```
VPC (10.0.0.0/16)
├── Public Subnet (10.0.1.0/24)   → Internet Gateway, NAT Gateway
└── Private Subnet (10.0.2.0/24)  → ECS Fargate tasks
```

- ECS tasks run in **private subnets** — no inbound internet access
- Outbound traffic (GitHub, Bedrock regional endpoint) routes through **NAT Gateway**
- **VPC endpoints** for S3 and Secrets Manager (optional, reduces NAT Gateway traffic)

### Amazon CloudWatch

- **Log groups**: one per ECS task definition (default retention: 30 days)
- **Metrics**: ECS CPU/memory, SQS queue depth (for auto-scaling)
- **Alarms**: DLQ message count > 0 → alert on failed tasks

## IAM Roles

### Agent Task Role (attached to running container)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": "arn:aws:bedrock:REGION::foundation-model/anthropic.claude-*"
    },
    {
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:ChangeMessageVisibility"],
      "Resource": "arn:aws:sqs:REGION:ACCOUNT:autonomous-agents-queue"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::autonomous-agents-workspace",
        "arn:aws:s3:::autonomous-agents-workspace/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:REGION:ACCOUNT:secret:/autonomous-agents/github/*"
    }
  ]
}
```

### ECS Task Execution Role (used by ECS control plane)

Standard AWS-managed policy: `AmazonECSTaskExecutionRolePolicy`, plus:

```json
{
  "Effect": "Allow",
  "Action": ["ecr:GetAuthorizationToken", "ecr:BatchGetImage", "ecr:GetDownloadUrlForLayer"],
  "Resource": "*"
}
```

## Scaling Strategies

**Manual scaling** (dev): set ECS service desired count to 0 when idle, 1+ when processing.

**Automatic scaling** (production):

```
SQS queue depth (ApproximateNumberOfMessagesVisible)
        │
        ▼
Application Auto Scaling
        │
        ▼
ECS Service (min=0, max=10, scale-out threshold=1 message, scale-in after 5 min idle)
```

Configure via CDK `aws_applicationautoscaling.StepScalingPolicy`.
