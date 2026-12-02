# Autonomous Cloud Coding Agents

This plugin guides you through setting up the
[sample-autonomous-cloud-coding-agents](https://aws-samples.github.io/sample-autonomous-cloud-coding-agents)
infrastructure on your own AWS account from scratch.

## What it does

The skill walks you through deploying an AWS environment where autonomous AI coding agents run
entirely in the cloud — no local machine required. Submit a coding task, and Amazon Bedrock
AgentCore Runtime picks it up, runs an AI coding agent (backed by Amazon Bedrock/Claude), clones
your repository, implements the task, and opens a pull request.

## Skills

| Skill                            | Triggers on                                                     |
| -------------------------------- | --------------------------------------------------------------- |
| `autonomous-cloud-coding-agents` | "set up autonomous agents on AWS", "deploy coding agents", etc. |

## Architecture

- **Amazon Bedrock AgentCore Runtime** — fully managed agent execution (no VPC/ECS/NAT needed)
- **Amazon Bedrock** — Claude AI model access
- **Amazon SQS** — task queue
- **Amazon S3** — workspace storage
- **AWS IAM** — least-privilege roles
- **Amazon CloudWatch** — logs and metrics
- **AWS Secrets Manager** — GitHub credentials

## Quick Start

1. Install the plugin via `/plugin install autonomous-cloud-coding-agents@agent-plugins-for-aws`
2. Tell Claude: _"Set up autonomous cloud coding agents on my AWS account"_
3. The skill guides you through the full setup

## References

- [Sample repo](https://github.com/aws-samples/sample-autonomous-cloud-coding-agents)
- [Project docs](https://aws-samples.github.io/sample-autonomous-cloud-coding-agents)
- [Prerequisites](skills/autonomous-cloud-coding-agents/references/prerequisites.md)
- [AWS Architecture](skills/autonomous-cloud-coding-agents/references/aws-architecture.md)
- [Cost Estimation](skills/autonomous-cloud-coding-agents/references/cost-estimation.md)
