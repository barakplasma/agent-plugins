# AWS Architecture

## Overview

The autonomous cloud coding agents system uses **Amazon Bedrock AgentCore Runtime** as the
managed compute layer — no ECS clusters, container registries, or VPC configuration to maintain.
Submit a task to an SQS queue; AgentCore Runtime picks it up, runs the AI coding agent,
clones the target repository, executes the requested coding task, and opens a pull request.

> **Region**: this guide defaults to `eu-west-1`. If you need a different region, respond with
> the region code (e.g. `us-east-1`) and the instructions will adapt accordingly. Confirm that
> your target Claude model is available in that region before deploying.

```
GitHub (webhook/PAT)
        │
        ▼
    SQS Queue ──────────────────────────────────────┐
        │                                           │
        ▼                                           │
  AgentCore Runtime                        CloudWatch Logs
  (managed agent)                                   │
        │                                           │
        ├── calls Amazon Bedrock (Claude)           │
        ├── integrates with GitHub App/PAT          │
        ├── writes artifacts to S3                  │
        └── opens PR via GitHub App                 │
                                                    │
  IAM Role ──────────────────────────────────────────┘
  (least privilege: Bedrock + SQS + S3)
```

## Component Details

### Amazon SQS (Task Queue)

- **Standard queue** (at-least-once delivery) or **FIFO queue** (exactly-once, ordered)
- Each message contains the task description, target repo, and branch
- **Visibility timeout**: set to agent execution time + buffer (default: 1 hour)
- **Dead-letter queue (DLQ)**: catches messages that fail after `maxReceiveCount` retries
- Agents are invoked on each message; AgentCore scales automatically with queue depth

### Amazon Bedrock AgentCore Runtime

AgentCore Runtime is a fully managed execution environment for AI agents. AWS handles
compute, networking, and scaling — no ECS clusters, ECR images, or VPC configuration required.

- **Managed runtime**: submit an agent definition (code + tools); AgentCore runs it on demand
- **Built-in networking**: outbound internet access is managed by AWS — no NAT Gateway needed
- **Auto-scaling**: scales to zero when idle; scales out as queue depth increases
- **Sessions**: each agent invocation gets an isolated session context
- **Logging**: execution logs are automatically forwarded to CloudWatch Logs

**Recommended configuration:**

| Setting             | Value                                               |
| ------------------- | --------------------------------------------------- |
| Agent runtime model | `anthropic.claude-3-5-sonnet-20241022-v2:0`         |
| Region              | `eu-west-1` (or your chosen region)                 |
| Idle timeout        | 5 minutes (AgentCore stops billing when no session) |
| Max sessions        | Set based on expected concurrency (default: 10)     |

### Amazon Bedrock

- AgentCore Runtime calls Bedrock's `InvokeModel` API internally to access Claude
- The AgentCore execution role needs: `bedrock:InvokeModel` on the target model ARN
- Throughput: use **On-Demand** for dev; **Provisioned Throughput** for production SLAs
- **Region**: default is `eu-west-1`
  (Claude 3.5 Sonnet is also available in `us-east-1`, `us-west-2`, `ap-northeast-1`)

### Amazon S3 (Workspace Storage)

- Each agent invocation gets an isolated prefix: `s3://bucket/tasks/{task-id}/`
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

The AgentCore execution role gets `secretsmanager:GetSecretValue` on these paths only.

### Amazon CloudWatch

- **Log groups**: one per AgentCore agent (default retention: 30 days)
- **Metrics**: AgentCore invocation count, duration, error rate; SQS queue depth
- **Alarms**: DLQ message count > 0 → alert on failed tasks

## IAM Roles

### AgentCore Execution Role (used by the agent at runtime)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": "arn:aws:bedrock:eu-west-1::foundation-model/anthropic.claude-*"
    },
    {
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:ChangeMessageVisibility"],
      "Resource": "arn:aws:sqs:eu-west-1:ACCOUNT:autonomous-agents-queue"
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
      "Resource": "arn:aws:secretsmanager:eu-west-1:ACCOUNT:secret:/autonomous-agents/github/*"
    }
  ]
}
```

### AgentCore Service Role (used by AgentCore control plane)

Trust policy principal: `bedrock.amazonaws.com`

```json
{
  "Effect": "Allow",
  "Action": [
    "bedrock-agentcore:StartAgentRuntime",
    "bedrock-agentcore:StopAgentRuntime",
    "logs:CreateLogGroup",
    "logs:CreateLogDelivery",
    "logs:PutLogEvents"
  ],
  "Resource": "*"
}
```

## Scaling Strategies

**Automatic scaling (default with AgentCore):**

AgentCore Runtime scales automatically — no manual configuration needed. Each incoming SQS
message triggers an agent invocation; AgentCore manages concurrency limits.

```
SQS queue depth (ApproximateNumberOfMessagesVisible)
        │
        ▼
AgentCore Runtime (auto-scales; max sessions = configurable)
        │
        ▼
Agent executes, posts PR, session ends (billing stops)
```

**Manual concurrency cap** (cost control): set `maxConcurrentSessions` in the AgentCore
agent definition to limit parallel spend during development.
